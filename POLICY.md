# ⚖️ Kozen Pipeline — Disclaimer and Usage Policy

## 🌟 Open Source Distribution

Kozen Pipeline is distributed under the **Apache License, Version 2.0**. You may obtain a copy of the licence at [https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the licence is distributed on an "AS IS" basis, without warranties or conditions of any kind, either express or implied.

## 🎯 Purpose and Vision

Kozen Pipeline provides a declarative, template-driven mechanism for orchestrating Infrastructure as Code (IaC) operations across multiple cloud providers. The project aims to simplify the full infrastructure lifecycle (deploy, undeploy, validate, status, destroy) through a unified Kozen module interface backed by the Pulumi Automation API and a lightweight Node.js execution engine.

## 📦 Officially Maintained Modules

The following modules are maintained by Kozen Labs:

| Module | npm package | Description |
|---|---|---|
| Kozen Engine | `@kozen/engine` | Core task execution framework |
| Kozen Pipeline | `@kozen/pipeline` | IaC pipeline orchestration |
| Kozen Secret | `@kozen/secret` | AWS Secrets Manager integration |
| Kozen Trigger | `@kozen/trigger` | MongoDB Change Stream event handler |
| Kozen IAM Rectification | `@kozen/iam-rectification` | MongoDB IAM permission validation |

## ✅ Contributions

Contributions are welcome. Open a pull request or file an issue at [https://github.com/kozen-labs/pipeline/issues](https://github.com/kozen-labs/pipeline/issues). Follow the existing code style and include tests for any new behaviour. All contributions must be submitted under the same Apache-2.0 licence.

## ⚠️ Liability Disclaimer

This software is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of this software.

Use of this module in production environments is at the user's own risk. The authors recommend thorough testing in non-production environments before deployment.

This module interacts with live cloud infrastructure (AWS, MongoDB Atlas, Kubernetes). Any resources it provisions, modifies, or destroys are the user's responsibility. Review all templates and configurations carefully before running deploy or destroy operations.

## 📚 Final Notes

- Bug reports and feature requests: [https://github.com/kozen-labs/pipeline/issues](https://github.com/kozen-labs/pipeline/issues)
- Repository: [https://github.com/kozen-labs/pipeline](https://github.com/kozen-labs/pipeline)
- npm package: [https://www.npmjs.com/package/@kozen/pipeline](https://www.npmjs.com/package/@kozen/pipeline)

---

← Previous: [Home](https://github.com/kozen-labs/pipeline/wiki) | Next: — →
