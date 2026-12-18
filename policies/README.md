# Try the Terraform policy locally

Run this walkthrough from the repository root with OPA 0.59.0, the version pinned for unit tests in the deployment workflow. It uses a synthetic plan and requires no AWS credentials, Terraform state or live resources.

```mermaid
flowchart LR
    A[Synthetic resource change] --> B[policy.tfplan.deny]
    B --> C{Any violations?}
    C -->|Yes| D[Inspect the resource address and tag]
    C -->|No| E[Empty set for this fixture]
```

## Check an update with an empty cost center

```sh
opa test policies/ -v
opa eval --format pretty --data policies/tfplan.rego --stdin-input 'data.policy.tfplan.deny' <<'JSON'
{
  "resource_changes": [{
    "address": "aws_instance.demo",
    "type": "aws_instance",
    "change": {
      "actions": ["update"],
      "after": {"tags": {"CostCenter": ""}}
    }
  }]
}
JSON
```

Look for `aws_instance.demo has empty CostCenter tag`. OPA can evaluate a query successfully even when the result contains violations. Inspect the returned values.

## Test the boundary cases

Change just the indicated field in the example and repeat the evaluation.

| Change | Expected result |
| --- | --- |
| Set `"CostCenter": "FIN-42"` | No denials |
| Replace the tags map with `"tags": {}` | `aws_instance.demo missing CostCenter tag` |
| Replace the action list with `["delete"]` | No tag denial |
| Replace the whole after object with `"after": {}` | No tag denial because the rule requires a tags map |

## Scope

The [plan policy](tfplan.rego) reads `resource_changes`. The separate [tag](tags.rego) and [S3](s3.rego) examples read a single `resource` object. Passing one input format to a rule expecting the other can produce misleading empty results.

The S3 plan checks compare aggregate counts. They do not verify which bucket each access block or versioning resource belongs to. A clean result alone cannot establish per-bucket coverage.
