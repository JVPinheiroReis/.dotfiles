---
trigger: model_decision
description: "Separate AWS account/deployment settings (samconfig.toml) from project infrastructure definitions (template.yaml) when editing SAM projects."
---

# SAM Configuration Boundary

- **Account & Deploy Settings (`samconfig.toml`)**: Keep everything tied to the user's AWS account or deployment environment in `samconfig.toml` (e.g., `region`, `stack_name`, `s3_prefix`, `resolve_s3`, `capabilities`, `tags`, SSM parameter paths such as `DatabaseUrlParamName`, and per-environment overrides).
- **Project Definition (`template.yaml`)**: Keep everything defining the application and its architecture in `template.yaml` (resources, runtimes, handlers, policies, routes, parameter declarations, outputs). Do not place account-specific defaults or paths in `template.yaml` or application code.
