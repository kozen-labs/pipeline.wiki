# 🔌 Kozen Integration

This page explains how to load Kozen Pipeline into a Kozen application and how to satisfy its IoC token requirements. Read this page before deploying the module in a production host.

## 🌟 Module Loading

Load Kozen Pipeline at runtime using the `--moduleLoad` flag or the `KOZEN_MODULE_LOAD` environment variable.

```bash
# CLI — load the module and run an action
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:deploy --template=atlas.basic

# Environment variable approach
export KOZEN_MODULE_LOAD=@kozen/pipeline
npx kozen --action=pipeline:deploy --template=atlas.basic
```

Load multiple modules together (example: pipeline + secret for managed credentials):

```bash
npx kozen \
  --moduleLoad=@kozen/pipeline \
  --moduleLoad=@kozen/secret \
  --action=pipeline:deploy \
  --template=atlas.basic \
  --envFile=.env
```

**Note:** Module load order matters when modules depend on each other's IoC tokens. Load `@kozen/secret` before `@kozen/pipeline` so that the `secret:manager` token is available when `core:processor` is initialised.

---

## ⚙️ IoC Token Registry

### Tokens registered by this module

All tokens below are registered when `PipelineModule.register()` is called.

| Token | Class | Lifetime | Description |
|---|---|---|---|
| `pipeline:manager` | `PipelineManager` | singleton | Main pipeline orchestrator |
| `pipeline:stack:manager` | `StackManager` | transient | Bridge: selects Pulumi or Node backend based on template |
| `pipeline:stack:manager:pulumi` | `StackManagerPulumi` | transient | Pulumi Automation API backend |
| `pipeline:stack:manager:node` | `StackManagerNode` | transient | Node.js in-process backend |
| `core:processor` | `ProcessorService` | singleton | Variable resolution engine |
| `Atlas` | `Atlas` | transient | MongoDB Atlas component |
| `EKS` | `K8AwsEks` | transient | Amazon EKS component |
| `ECR` | `ECR` | transient | Amazon ECR component |
| `K8Pods` | `K8Pods` | transient | Kubernetes Pods component |
| `Docker` | `Docker` | transient | Docker component |
| `CLI` | `CLI` | transient | CLI command component |
| `API` | `API` | transient | REST API component |
| `DemoFirst` | `DemoFirst` | transient | Demo first-stage component |
| `DemoSecond` | `DemoSecond` | transient | Demo second-stage component |

CLI-type registration (when `config.type === "cli"`) additionally registers:

| Token | Class | Lifetime | Description |
|---|---|---|---|
| `pipeline:controller:cli` | `PipelineCLIController` | transient | CLI action dispatcher |

MCP-type registration (when `config.type === "mcp"`) additionally registers:

| Token | Class | Lifetime | Description |
|---|---|---|---|
| `pipeline:controller:mcp` | `PipelineMCPController` | transient | MCP tool dispatcher |

### Tokens this module requires from the host

These tokens are **not** registered by `@kozen/pipeline`. The host application must provide them before calling `PipelineManager.configure()`.

| Token | Interface | Required by | How to provide |
|---|---|---|---|
| `template:manager` | `ITemplateManager` | `PipelineManager` | Register a custom implementation (see below) |
| `secret:manager` | `ISecretManager` | `ProcessorService` (for `type: "secret"` and `type: "protected"` variables) | Use `@kozen/secret` or a custom implementation |

Tokens provided by `@kozen/engine` (no action needed):

| Token | Description |
|---|---|
| `logger:service` | Structured logger |
| `core:file` | File service used by the CLI controller's `help()` method |
| `Env` | Environment variable helper used by `PipelineManager` |
| `IoC` | IoC container self-reference |

---

## 🤖 Registering `template:manager`

`template:manager` is the only mandatory external token. Without it, `PipelineManager.configure()` throws:

```
PipelineManager requires a 'template:manager' token registered in IoC.
Register an ITemplateManager implementation before loading @kozen/pipeline.
```

### Option A: via `cfg/config.json` dependencies

```json
// cfg/config.json
{
  "id": "my-app",
  "project": "my-app",
  "stack": "dev",
  "dependencies": {
    "template:manager": {
      "target": "FileTemplateManager",
      "type": "class",
      "lifetime": "singleton",
      "path": "./dist/services/FileTemplateManager"
    }
  }
}
```

The `path` is resolved relative to the working directory. The `target` is the exported class name from that file.

### Option B: via `ioc.json` in the host module

```json
// src/configs/ioc.json (host application)
{
  "template:manager": {
    "target": "FileTemplateManager",
    "type": "class",
    "lifetime": "singleton",
    "path": "../services/FileTemplateManager"
  }
}
```

### Option C: programmatically at startup

```typescript
import { IoC } from '@kozen/engine';
import { FileTemplateManager } from './services/FileTemplateManager';

const ioc = new IoC();
await ioc.register({
  'template:manager': {
    target: FileTemplateManager,
    type: 'class',
    lifetime: 'singleton'
  }
});
```

---

## 🔐 Registering `secret:manager` (optional but recommended)

`secret:manager` is required only when templates use `type: "secret"` or `type: "protected"` variable descriptors. Without it, `ProcessorService` will warn (not throw) and skip those variables.

Use `@kozen/secret` for a production-ready implementation backed by AWS Secrets Manager:

```bash
npm install @kozen/secret
```

```bash
npx kozen \
  --moduleLoad=@kozen/secret \
  --moduleLoad=@kozen/pipeline \
  --action=pipeline:deploy \
  --template=atlas.basic \
  --envFile=.env
```

**Note:** `@kozen/secret` registers the `secret:manager` token automatically. Load it before `@kozen/pipeline` to ensure the token is available when `core:processor` is resolved.

---

## 🏭 Two-Module Composition Example

The most common production composition: Kozen Secret (credentials) + Kozen Pipeline (deployment).

```bash
# .env
KOZEN_MODULE_LOAD=@kozen/secret,@kozen/pipeline
KOZEN_TEMPLATE=atlas.basic
KOZEN_STACK=prod

# AWS credentials for @kozen/secret
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

# Pulumi for @kozen/pipeline
PULUMI_CONFIG_PASSPHRASE=my-secure-passphrase
PULUMI_BACKEND_URL=s3://my-pulumi-state
```

```bash
npx kozen --action=pipeline:deploy --envFile=.env
```

---

## 📚 References

- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): IoC container, module loading, `--moduleLoad` flag
- [Kozen Secret](https://github.com/kozen-labs/secret/wiki): `secret:manager` production implementation
- [API](https://github.com/kozen-labs/pipeline/wiki/API): `ITemplateManager` and `ISecretManager` interface definitions
- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): environment variables and config.json reference
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [API](https://github.com/kozen-labs/pipeline/wiki/API) | Next: [POLICY](https://github.com/kozen-labs/pipeline/wiki/POLICY) →
