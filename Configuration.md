# 🔧 Configuration

Kozen Pipeline is configured through a combination of CLI flags, environment variables, a `.env` file, a `cfg/config.json` host configuration, and JSON template files. This page covers only module-specific options. For engine-level variables (`KOZEN_LOG_LEVEL`, `KOZEN_LOG_TYPE`, etc.), see the [Kozen Engine Configuration](https://github.com/kozen-labs/engine/wiki/Configuration).

## 🌟 Configuration Layers

Settings are resolved in the following priority order (highest wins):

```
CLI flag  >  environment variable  >  .env file  >  default
```

For the host application config (`cfg/config.json`), the path is resolved using `--config` or `KOZEN_CONFIG`, defaulting to `cfg/config.json` in the working directory.

---

## ⚙️ Environment Variables

All Kozen Pipeline variables use the `KOZEN_` prefix to align with engine conventions.

| Variable | CLI flag | Required | Default | Description |
|---|---|---|---|---|
| `KOZEN_CONFIG` | `--config` | No | `cfg/config.json` | Path to the host application config file |
| `KOZEN_ACTION` | `--action` | Yes | — | Pipeline action to execute (`deploy`, `undeploy`, `destroy`, `validate`, `status`) |
| `KOZEN_STACK` | `--stack` | No | `dev` | Environment identifier passed to the stack (e.g., `dev`, `staging`, `prod`) |
| `KOZEN_PROJECT` | `--project` | No | auto-generated | Project identifier for resource grouping across cloud providers |
| `KOZEN_TEMPLATE` | `--template` | Yes (for `deploy`, `validate`) | — | Template name to load from the `template:manager` |
| `PULUMI_CONFIG_PASSPHRASE` | — | Yes (Pulumi backend) | — | Passphrase for encrypting Pulumi stack state. Required when `orchestrator: "Pulumi"` |
| `PULUMI_BACKEND_URL` | — | No | `s3://kozen-pulumi-stacks` | Pulumi state backend URL. Supports S3, GCS, Azure Blob, and local paths |
| `KOZEN_ENV_ACTION` | — | No | `EXPOSE` | Controls whether deployment outputs are written to the environment. Set to any other value to suppress |

**Note:** `PULUMI_CONFIG_PASSPHRASE` is enforced in code. If it is not set and the template uses `orchestrator: "Pulumi"`, the deployment will throw a descriptive error rather than silently fail.

---

## 📝 Template Schema

A template is a JSON file that declares the infrastructure stack and the components to deploy. Templates are loaded at runtime by the registered `template:manager`. The schema mirrors the `ITemplate` interface.

```json
// cfg/templates/k8s.standard.json
{
  "name": "k8s.standard",
  "description": "Standard Kubernetes application deployment on AWS EKS",
  "engine": "kozen-pipeline",
  "stack": {
    "name": "prod",
    "project": "my-app",
    "orchestrator": "Pulumi",
    "workspace": {
      "runtime": "nodejs",
      "url": "s3://my-pulumi-state-bucket"
    },
    "components": [
      {
        "name": "EKS",
        "input": [
          { "name": "AWS_REGION",     "type": "environment" },
          { "name": "AWS_ACCOUNT_ID", "type": "environment" },
          { "name": "clusterName",    "type": "static", "value": "my-app-cluster" }
        ],
        "setup": [
          { "name": "AWS_REGION", "type": "environment" }
        ]
      },
      {
        "name": "K8Pods",
        "input": [
          { "name": "clusterEndpoint", "type": "reference", "value": "EKS.endpoint" },
          { "name": "imageTag",        "type": "static",    "value": "v1.2.3" }
        ]
      }
    ]
  }
}
```

### Template fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | No | Human-readable template identifier |
| `description` | `string` | No | Template purpose and notes |
| `engine` | `string` | No | Documentation tag (not enforced at runtime) |
| `stack.name` | `string` | No | Stack environment name (overridden by `--stack` flag) |
| `stack.project` | `string` | No | Project identifier (overridden by `--project` flag) |
| `stack.orchestrator` | `"Pulumi"` or `"Node"` | No | Execution backend. Defaults to `"Pulumi"` |
| `stack.workspace.runtime` | `string` | No | Pulumi runtime (default: `"nodejs"`) |
| `stack.workspace.url` | `string` | No | Pulumi backend URL (falls back to `PULUMI_BACKEND_URL`) |
| `stack.components` | `IComponent[]` | No | Ordered list of components to execute |

---

## 🔧 Variable Resolution Types

Inside a component's `input`, `setup`, and `output` arrays, each item is a metadata descriptor (`IMetadata`) that defines how the variable's value is resolved. The `ProcessorService` (`core:processor` IoC token) handles all resolution.

| Type | Description | Required fields |
|---|---|---|
| `environment` | Reads the value from `process.env[name]` | `name` |
| `static` | Uses the literal `value` field | `name`, `value` |
| `reference` | Reads from the accumulated output of a previous component using dot notation | `name`, `value` (e.g., `"Atlas.connectionString"`) |
| `secret` | Delegates to the `secret:manager` IoC token for secure value retrieval | `name` |
| `protected` | Same as `secret`, encrypted in Pulumi state and logs | `name` |

```json
// Template input section example
"input": [
  { "name": "clusterName",    "type": "static",      "value": "prod-cluster" },
  { "name": "AWS_REGION",     "type": "environment" },
  { "name": "DB_PASSWORD",    "type": "secret" },
  { "name": "kubeEndpoint",   "type": "reference",   "value": "EKS.endpoint" },
  { "name": "encryptionKey",  "type": "protected" }
]
```

**Note:** `reference` resolution requires that the referenced component runs first in the `components` array. Components are executed sequentially in the order listed.

---

## 📝 Host Application Config

The host config (`cfg/config.json`) is loaded by the CLI controller before invoking `PipelineManager.configure()`. It can include an optional `dependencies` block to register additional IoC tokens, including the required `template:manager`.

```json
// cfg/config.json
{
  "id": "my-app-pipeline",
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

**Note:** This is the primary mechanism for registering `template:manager`. Without it, the pipeline will throw at startup. See [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration) for the full token requirement list.

---

## 🔐 Security Notes

- Never commit `PULUMI_CONFIG_PASSPHRASE`, `MONGODB_ATLAS_PRIVATE_KEY`, or any credential to version control.
- Add `.env` to `.gitignore`.
- Prefer `type: "secret"` metadata in templates for all sensitive values so they are handled by the `secret:manager` rather than being logged or written to plain state files.
- Use `type: "protected"` in Pulumi setup arrays to store values as encrypted Pulumi secrets in the state backend.

---

## 📚 References

- [Kozen Engine Configuration](https://github.com/kozen-labs/engine/wiki/Configuration): engine-level variables (`KOZEN_LOG_LEVEL`, `KOZEN_STACK`, etc.)
- [Pulumi Automation API backends](https://www.pulumi.com/docs/concepts/state/): supported state backend URL formats
- [Get Started](https://github.com/kozen-labs/pipeline/wiki/Get-Started): step-by-step first deployment
- [Kozen Integration](https://github.com/kozen-labs/pipeline/wiki/Kozen-Integration): IoC token registration patterns
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [Get Started](https://github.com/kozen-labs/pipeline/wiki/Get-Started) | Next: [Pipeline via CLI](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-CLI) →
