# 🧠 Kozen Pipeline API

This page documents the public TypeScript API of `@kozen/pipeline`: all exports, interfaces, service classes, and programmatic usage patterns.

## 🌟 Public Exports

```typescript
// All public exports from @kozen/pipeline
import {
  PipelineModule,    // KzModule subclass — entry point for Kozen IoC loading
  ProcessorService,  // Variable resolution engine — usable standalone
  ITemplate,         // Template definition interface
  ITemplateManager,  // Template loader interface — implement this for your source
  IProcessorService, // ProcessorService interface
  IOutputResult,     // Result envelope for variable resolution
  ISecretManager,    // Secret resolver interface
} from '@kozen/pipeline';
```

**Note:** `PipelineManager`, `PipelineCLIController`, `PipelineMCPController`, `StackManager`, `StackManagerPulumi`, and `StackManagerNode` are registered in the IoC container and resolved at runtime. They are not part of the public import surface.

---

## 🏭 PipelineModule

The Kozen module entry point. Extends `KzModule` from `@kozen/engine`.

```typescript
import PipelineModule from '@kozen/pipeline';

// Constructor sets:
//   metadata.alias   = 'pipeline'
//   metadata.name    = '@kozen/pipeline'
//   metadata.version = (from package.json)
const module = new PipelineModule();
```

### `register(config, opts?)`

Returns the IoC dependency map based on the application type.

| `config.type` | Tokens registered |
|---|---|
| `"cli"` | `ioc.json` + `cli.json` (includes `pipeline:controller:cli`) |
| `"mcp"` | `ioc.json` + `mcp.json` (includes `pipeline:controller:mcp`) |
| any other | `ioc.json` only (core services + components) |

All paths in the dependency map are resolved to absolute paths by `this.fix(dep)` before returning.

---

## ⚙️ ProcessorService

The variable resolution engine. Registered as `core:processor` (singleton) in the IoC container. Also exported directly for standalone use.

**Constructor:**

```typescript
new ProcessorService(config?: object, dependency?: {
  srvSecret?: ISecretManager;
  assistant?: IIoC;
  logger?: ILogger;
})
```

### `process(inputs, scope?, flow?)`

Resolves an array of `IMetadata` descriptors and returns a flat `IStruct` of resolved values.

```typescript
const processor = new ProcessorService({}, { srvSecret: mySecretManager });

const result = await processor.process([
  { name: 'DB_HOST',    type: 'environment' },
  { name: 'clusterUrl', type: 'reference', value: 'Atlas.endpoint' },
  { name: 'API_KEY',    type: 'secret' },
  { name: 'region',     type: 'static', value: 'us-east-1' }
], scopeFromPreviousComponents, 'flow-abc123');
// result: { DB_HOST: '...', clusterUrl: '...', API_KEY: '...', region: 'us-east-1' }
```

### `map(inputs, flow?)`

Returns an `IOutputResult` with items (resolved values) and warns (failed resolutions).

### `transform(def, scope?, result?, flow?, index?)`

Resolves a single `IMetadata` descriptor in the context of an existing scope. Used internally by `process()`.

**Note:** Variable resolution is sequential: each item in `inputs` is processed in order, so `reference` variables can safely depend on values resolved earlier in the same batch.

---

## 📝 Interfaces

### `ITemplate`

Defines the structure of a pipeline template file.

```typescript
interface ITemplate {
  name?:        string;        // Template identifier
  description?: string;        // Human-readable description
  engine?:      string;        // Documentation tag
  stack?:       IStackOptions; // Infrastructure stack definition
}
```

### `ITemplateManager`

Implement this interface to provide templates from any source (filesystem, database, remote API).

```typescript
interface ITemplateManager {
  load<T = ITemplate>(name: string, opts?: { flow?: string }): Promise<T>;
  list(): Promise<ITemplate[]>;
}
```

Register your implementation under the `template:manager` IoC token. This token is required by `PipelineManager` and must be present before calling `configure()`.

### `IProcessorService`

```typescript
interface IProcessorService {
  process(inputs: IMetadata[], scope?: IStruct, flow?: string): Promise<IStruct>;
  map(inputs: IMetadata[], flow?: string): Promise<IOutputResult>;
  transform(def: IMetadata | string, scope?: IStruct, result?: IStruct, flow?: string, index?: number): Promise<IStruct>;
}
```

### `IOutputResult`

```typescript
interface IOutputResult {
  items?: IStruct;  // Successfully resolved variables
  warns?: IStruct;  // Variables that failed resolution (non-fatal)
}
```

### `ISecretManager`

```typescript
interface ISecretManager {
  resolve(key: string, opts?: { flow?: string }): Promise<any>;
}
```

Register your implementation under the `secret:manager` IoC token. Used by `ProcessorService` for `type: "secret"` and `type: "protected"` variables. `@kozen/secret` provides a production implementation backed by AWS Secrets Manager.

---

## 🏭 Component Catalog

Nine infrastructure components ship with the module. Each is a `KzComponent` subclass registered under its IoC token (transient lifetime).

| IoC token | Class | Description |
|---|---|---|
| `Atlas` | `Atlas` | MongoDB Atlas cluster |
| `EKS` | `K8AwsEks` | Amazon EKS Kubernetes cluster |
| `ECR` | `ECR` | Amazon ECR container registry |
| `K8Pods` | `K8Pods` | Kubernetes Pod deployments |
| `Docker` | `Docker` | Docker image builds and management |
| `CLI` | `CLI` | CLI-command-based component |
| `API` | `API` | REST API component |
| `DemoFirst` | `DemoFirst` | Demo first-stage component |
| `DemoSecond` | `DemoSecond` | Demo second-stage component |

**Note:** The `EKS` token maps to class `K8AwsEks` (the folder is named `EKS/` but the exported class is `K8AwsEks`). Templates must use `"name": "EKS"` to reference this component — use the IoC token, not the class name.

---

## 🔧 Programmatic Usage

### With Kozen IoC (recommended)

```typescript
// src/main.ts
import { IoC, Env } from '@kozen/engine';
import PipelineModule from '@kozen/pipeline';
import { FileTemplateManager } from './services/FileTemplateManager';

const ioc = new IoC();

// Register the required external tokens
await ioc.register({
  'template:manager': {
    target: FileTemplateManager,
    type: 'class',
    lifetime: 'singleton'
  }
});

// Load the pipeline module
const module = new PipelineModule();
const deps = await module.register({ type: 'cli' });
await ioc.register(deps!);

// Resolve the pipeline manager and run
const pipeline = await ioc.resolve('pipeline:manager');
await pipeline.configure({ id: 'my-run', project: 'my-app', stack: 'dev' }, ioc);

const result = await pipeline.deploy({
  template: 'atlas.basic',
  action:   'deploy',
  project:  'my-app',
  stack:    'dev'
});

console.log(result.success, result.message);
```

### Standalone ProcessorService (no IoC)

```typescript
import { ProcessorService } from '@kozen/pipeline';

const processor = new ProcessorService();

const vars = await processor.process([
  { name: 'DB_HOST',  type: 'environment' },
  { name: 'DB_PORT',  type: 'static', value: '27017' },
  { name: 'DB_NAME',  type: 'static', value: 'orders' }
]);

console.log(vars); // { DB_HOST: 'localhost', DB_PORT: '27017', DB_NAME: 'orders' }
```

---

## 📚 References

- [Kozen Engine public API](https://github.com/kozen-labs/engine/wiki/Public-API): `IMetadata`, `IStruct`, `KzComponent`, `BaseService`, `IoC`
- [Kozen Secret](https://github.com/kozen-labs/secret/wiki): production `ISecretManager` implementation
- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): variable resolution types reference
- [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration): IoC token table and module loading
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [Pipeline via MCP](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-MCP) | Next: [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration) →
