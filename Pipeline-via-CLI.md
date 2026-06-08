# 🖥️ Kozen Pipeline via CLI

The Kozen Pipeline CLI exposes five actions for the full infrastructure lifecycle. All actions are invoked through the Kozen binary using the `pipeline:` prefix.

## 🌟 Available Actions

| Action | Description | `--template` required |
|---|---|---|
| `deploy` | Provision and start all components defined in the template | Yes |
| `undeploy` | Stop active resources without deleting definitions | No |
| `destroy` | Permanently remove all stack resources and state | No |
| `validate` | Verify template syntax and component IoC token availability | Yes |
| `status` | Report the current state of a deployed stack | No |

---

## ⚙️ Global Flags

These flags apply to every action.

| Flag | Env var | Required | Default | Description |
|---|---|---|---|---|
| `--action` | `KOZEN_ACTION` | Yes | — | Action to execute (e.g., `pipeline:deploy`) |
| `--template` | `KOZEN_TEMPLATE` | Action-dependent | — | Template name to load |
| `--stack` | `KOZEN_STACK` | No | `dev` | Stack environment identifier |
| `--project` | `KOZEN_PROJECT` | No | auto-generated | Project identifier |
| `--config` | `KOZEN_CONFIG` | No | `cfg/config.json` | Path to host application config |
| `--moduleLoad` | `KOZEN_MODULE_LOAD` | Yes | — | Loads `@kozen/pipeline` into the Kozen runtime |
| `--envFile` | — | No | — | Path to a `.env` file to load before execution |

---

## 🚀 Action Reference

### deploy

Provisions infrastructure defined in the template and runs all components.

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:deploy \
  --template=atlas.basic \
  --stack=prod \
  --project=my-app \
  --config=cfg/config.json \
  --envFile=.env
```

What happens during deploy:
1. Template is loaded via `template:manager`.
2. The stack manager (`pipeline:stack:manager`) is resolved from IoC.
3. Component `setup` arrays are processed to build Pulumi stack configuration.
4. Component `input` arrays are resolved by `ProcessorService` (variables, secrets, references).
5. All components execute in sequence.
6. Component `output` arrays are collected and optionally written to the environment.

Expected output on success:

```
{ "level": "INFO",  "src": "Service:Pipeline:Deploy:Init", "message": "Initiation of the deployment process", "data": { "templateName": "atlas.basic", "components": 1 } }
{ "level": "INFO",  "src": "Service:Stack:Pulumi:deploy",  "message": "Stack output: Updating (1)..." }
{ "level": "DEBUG", "src": "Service:Pipeline:Deploy:End",  "message": "End of deployment process" }
```

**Note:** Set `KOZEN_ENV_ACTION=EXPOSE` (default) to write stack outputs to the environment after deploy. Set any other value to suppress environment exposure.

---

### undeploy

Stops active resources. For Pulumi stacks, runs `pulumi destroy` to remove cloud resources while preserving the stack definition. For Node stacks, calls the component's teardown program if configured.

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:undeploy \
  --template=atlas.basic \
  --stack=prod \
  --envFile=.env
```

**Note:** Providing `--template` is optional for `undeploy`. When provided, the `orchestrator` and workspace settings are read from the template's `stack` section.

---

### destroy

Permanently removes all stack resources. This is a destructive, irreversible operation.

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:destroy \
  --template=atlas.basic \
  --stack=prod \
  --envFile=.env
```

**Note:** `destroy` delegates to `stackAdm.undeploy()` internally, which runs `pulumi destroy` for Pulumi-backed stacks. The difference from `undeploy` is semantic: `destroy` removes the stack definition; `undeploy` is a graceful stop that preserves it.

---

### validate

Verifies that the template is loadable and that every component named in `stack.components` has a matching IoC token registered. No infrastructure changes are made.

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:validate \
  --template=k8s.standard \
  --envFile=.env
```

Example output when validation passes:

```
{ "level": "INFO", "src": "Controller:Pipeline:Validate", "data": { "template": "k8s.standard", "components": 2 } }
```

Example output when a component token is missing:

```json
{
  "success": false,
  "errors": ["Component IoC token not found: CustomComponent"],
  "message": "Template k8s.standard has 1 validation error(s)."
}
```

**Note:** `validate` only checks that IoC tokens exist. It does not attempt to connect to cloud providers or validate credentials.

---

### status

Reports the current state of a deployed stack.

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:status \
  --template=atlas.basic \
  --stack=prod \
  --envFile=.env
```

For Pulumi-backed stacks, `status` lists all active stacks in the workspace. For Node stacks, it returns a no-state-available message (Node backend maintains no persistent state).

---

## 🔧 Common Patterns

### Deploy to production with custom project ID

```bash
npx kozen --moduleLoad=@kozen/pipeline \
  --action=pipeline:deploy \
  --template=atlas.basic \
  --stack=production \
  --project=MyApp-v2.1 \
  --envFile=/etc/myapp/.env.prod
```

### Full lifecycle sequence (validate → deploy → status)

```bash
# Validate first
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:validate --template=atlas.basic --envFile=.env

# Deploy if valid
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:deploy   --template=atlas.basic --stack=dev --envFile=.env

# Check status
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:status   --template=atlas.basic --stack=dev --envFile=.env
```

### Teardown development environment

```bash
# Graceful stop (preserves state)
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:undeploy --template=atlas.basic --stack=dev --envFile=.env

# Full destroy (removes state)
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:destroy  --template=atlas.basic --stack=dev --envFile=.env
```

### Show built-in help

```bash
npx kozen --moduleLoad=@kozen/pipeline --action=pipeline:help
```

---

## 📚 References

- [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration): full environment variable and template reference
- [Kozen Engine CLI](https://github.com/kozen-labs/engine/wiki/App-CLI): Kozen binary flags and `--moduleLoad` pattern
- [Get Started](https://github.com/kozen-labs/pipeline/wiki/Get-Started): first deployment walkthrough
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/pipeline/wiki/POLICY): usage terms and licence

---

← Previous: [Configuration](https://github.com/kozen-labs/pipeline/wiki/Configuration) | Next: [Pipeline via MCP](https://github.com/kozen-labs/pipeline/wiki/Pipeline-via-MCP) →
