# Proposal for project API key creation settings

Let teams block new user-owned keys in a sandbox while allowing new service
account keys there and leaving other projects unchanged.
[`openai_organization_api_key_settings`](https://github.com/openai/terraform-provider-openai/blob/63c5bb6c97f4434900876afd112ee4c55f6ff423/docs/resources/organization_api_key_settings.md)
applies to the entire organization.
[`openai_project`](https://github.com/openai/terraform-provider-openai/blob/63c5bb6c97f4434900876afd112ee4c55f6ff423/docs/resources/project.md)
has no key creation controls.

## Proposed Terraform interface

The proposed resource would manage key creation independently of the project
lifecycle. The provider does not yet support this example.

```terraform
resource "openai_project_api_key_settings" "sandbox" {
  project_id                      = "proj_sandbox"
  user_owned_project_keys_allowed = false
  service_account_keys_allowed    = true
}

import {
  to = openai_project_api_key_settings.sandbox
  id = "proj_sandbox"
}
```

Require both booleans so the plan shows both choices. Import by project ID,
refresh both settings to detect drift, and update them in place. Changing
`project_id` would replace only the settings resource. Destroy would remove only
the state entry, leaving the project's policy intact. No operation should
create, revoke, or store keys.

## API support needed

The [public OpenAPI specification](https://github.com/openai/openai-openapi/blob/ec0d6ee775182c1038bcbf9b587b8fcf41cfa37c/openapi.yaml)
defines reads and writes for `/organization/api_key_settings`. It exposes
project key expiry separately, but lacks project key creation policy operations
and corresponding fields on `Project` and `ProjectUpdateRequest`.

Can the Administration API expose project policy reads and writes? Two details
affect the Terraform schema.

- Can each setting inherit organization policy? If so, how can users restore
  inheritance after an explicit override?
- Can reads distinguish configured values from effective values? An organization
  restriction should always take precedence without causing perpetual drift.

## Offline checks for the provider generator

Use fake credentials and a local HTTP server.

- Import two projects with opposite policies. Change each flag independently
  on one project and check the exact request body, including explicit `false`.
  Only the target project should receive writes, using `OPENAI_ADMIN_KEY`.
- Simulate an external policy change and verify that refresh detects drift.
  After reconciliation, the next plan should be empty.
- Reject malformed import IDs before sending requests. Report unavailable
  governance and authorization errors without falling back to organization
  settings or another credential.
- Verify that destroy sends no mutation and replacement leaves the original
  project's policy unchanged.
