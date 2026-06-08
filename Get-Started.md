# 🚀 Get Started with Kozen Pipeline

Deploy your first cloud infrastructure stack in minutes using declarative JSON templates.

## ⚙️ Prerequisites

Before you begin, ensure you have:

- **Node.js 18 or later** installed
- An `@kozen/engine` project or a Kozen module host application
- A cloud provider account (MongoDB Atlas, AWS) for real deployments, or no account for dry-run validation

For Pulumi-backed stacks, the [Pulumi CLI](https://www.pulumi.com/docs/install/) must be installed and a backend (local or S3) must be accessible.

---

## 🚀 Simple Demo: Step by Step

Follow these steps to install, configure, and run your first Kozen Pipeline deployment.

### 📥 1. Install

Add Kozen Pipeline to your project.

```bash
npm install @kozen/pipeline
```

Confirm the Kozen CLI is available.

```bash
npx kozen --action=help
```

Load the pipeline help text to see available actions.

```bash
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:help
```

**Note:** Kozen Pipeline is a module for the Kozen framework. The `npx kozen` binary comes from `@kozen/engine`, which is installed automatically as a dependency.

### 📝 2. Create a pipeline template

A template defines the infrastructure stack and its components. Create a JSON template file in your project.

```bash
mkdir -p cfg/templates
```

```json
// cfg/templates/atlas.basic.json
{
  "name": "atlas.basic",
  "description": "Basic MongoDB Atlas cluster for development",
  "engine": "kozen-pipeline",
  "stack": {
    "name": "dev",
    "project": "my-app",
    "orchestrator": "Node",
    "components": [
      {
        "name": "Atlas",
        "input": [
          { "name": "MONGODB_ATLAS_ORG_ID",     "type": "environment" },
          { "name": "MONGODB_ATLAS_PUBLIC_KEY",  "type": "environment" },
          { "name": "MONGODB_ATLAS_PRIVATE_KEY", "type": "environment", "category": "secret" }
        ]
      }
    ]
  }
}
```

**Note:** The `orchestrator` field controls the execution engine. Use `"Node"` for local/programmatic runs and `"Pulumi"` for deployments that manage cloud state via the Pulumi Automation API.

### 🤖 3. Implement a template manager

Kozen Pipeline does not ship a built-in template loader. You must register a `template:manager` in the IoC container before the module can run. The simplest implementation reads JSON files from a directory.

```typescript
// src/services/FileTemplateManager.ts
import { readFile, readdir } from 'fs/promises';
import path from 'path';
import { ITemplate, ITemplateManager } from '@kozen/pipeline';

export class FileTemplateManager implements ITemplateManager {
  constructor(private dir: string = 'cfg/templates') {}

  async load<T = ITemplate>(name: string): Promise<T> {
    const filePath = path.join(this.dir, `${name}.json`);
    const raw = await readFile(filePath, 'utf8');
    return JSON.parse(raw) as T;
  }

  async list(): Promise<ITemplate[]> {
    const files = await readdir(this.dir);
    const templates = await Promise.all(
      files
        .filter(f => f.endsWith('.json'))
        .map(async f => {
          const raw = await readFile(path.join(this.dir, f), 'utf8');
          return JSON.parse(raw) as ITemplate;
        })
    );
    return templates;
  }
}
```

**Note:** Register this implementation under the `template:manager` IoC token in your application's `ioc.json` or by calling `ioc.register()` before loading the pipeline module. See [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration) for the full token registration pattern.

### 🔑 4. Set environment variables

Create a `.env` file with the credentials and configuration for your deployment.

```env
# .env (do not commit to version control)

# Kozen engine settings
KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
KOZEN_MODULE_LOAD=@kozen/pipeline

# Pipeline settings
KOZEN_TEMPLATE=atlas.basic
KOZEN_STACK=dev
KOZEN_PROJECT=my-app

# MongoDB Atlas credentials (required by Atlas component)
MONGODB_ATLAS_ORG_ID=5f1a2b3c4d5e6f7a8b9c0d1e
MONGODB_ATLAS_PUBLIC_KEY=abcdefgh
MONGODB_ATLAS_PRIVATE_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# Pulumi settings (required only for Pulumi orchestrator)
PULUMI_CONFIG_PASSPHRASE=my-secure-passphrase
PULUMI_BACKEND_URL=s3://my-pulumi-state-bucket
```

**Note:** Never commit this file to version control. Add `.env` to your `.gitignore`. For CI/CD environments, inject these values as native environment variables.

### 🧑‍💻 5. Run the first deployment

Validate the configuration before deploying to confirm all component tokens resolve correctly.

```bash
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:validate \
  --template=atlas.basic --stack=dev --envFile=.env
```

When validation succeeds, run the full deployment.

```bash
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:deploy \
  --template=atlas.basic --stack=dev --envFile=.env
```

### 🔍 6. Observe the output

A successful deployment prints structured log entries and returns a result object.

```
{ "level": "INFO", "src": "Service:Pipeline:Deploy:Init", "message": "Initiation of the deployment process", "data": { "templateName": "atlas.basic", "stackName": "dev", "components": 1 } }
{ "level": "INFO", "src": "Service:Stack:Node:deploy",    "message": "Stack dev deployed successfully." }
{ "level": "INFO", "src": "Service:Pipeline:Deploy:End",  "message": "End of deployment process" }
```

**Note:** Increase log verbosity by setting `KOZEN_LOG_LEVEL=DEBUG` in your `.env` file. The `flow` field in each log entry is a unique trace ID that threads through the entire deployment for correlation.

---

## ⚡ Next Steps

- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): full reference for templates, environment variables, and variable resolution types
- [Pipeline via CLI](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-CLI): all actions with flags and shell examples
- [Pipeline via MCP](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-MCP): connect to an AI assistant using the Model Context Protocol (MCP)
- [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration): load the module into an existing Kozen application and register external token dependencies

## 📚 References

- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): core framework documentation
- [Pulumi Automation API](https://www.pulumi.com/docs/using-pulumi/automation-api/): Pulumi documentation for programmatic stack management
- [MongoDB Atlas documentation](https://www.mongodb.com/docs/atlas/): Atlas cluster configuration reference
- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): all module-specific environment variables and template options
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [Home](https://github.com/kozen-labs/pipeline/wiki) | Next: [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration) →
