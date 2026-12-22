# <img src="https://images.mindcloud.co/apps/icons/paradym_1775146536880.png" alt="Paradym logo" width="28" height="28"> Paradym: Universal API

Issue, verify, and manage digital credentials with Paradym

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paradym/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://paradym.id
- **Vendor API docs:** https://paradym.id/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Mdoc Credential Template](actions/archive-mdoc-credential-template.md) | delete | Archives an mdoc credential template in Paradym. |
| [Archive Presentation Template](actions/archive-presentation-template.md) | delete | Archives a presentation template in Paradym. |
| [Archive Sd-Jwt Vc Credential Template](actions/archive-sd-jwt-vc-credential-template.md) | delete | Archives an SD-JWT VC credential template in Paradym. |
| [Batch Revoke Credentials](actions/batch-revoke-credentials.md) | update | Revokes issued credentials in bulk in Paradym. |
| [Create Certificate](actions/create-certificate.md) | create | Creates a certificate in Paradym. |
| [Create Mdoc Credential Template](actions/create-mdoc-credential-template.md) | create | Creates an mdoc credential template in Paradym. |
| [List Certificates](actions/list-certificates.md) | read | Retrieves a list of certificates from Paradym. |
| [List DIDs](actions/list-dids.md) | read | Retrieves a list of DIDs from Paradym. |
| [List Issued Credentials](actions/list-issued-credentials.md) | read | Retrieves issued credentials from Paradym. |
| [List Mdoc Credential Templates](actions/list-mdoc-credential-templates.md) | read | Retrieves mdoc credential templates from Paradym. |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Paradym. |
| [List Trusted Entities](actions/list-trusted-entities.md) | read | Retrieves a list of trusted entities from Paradym. |
| [Retrieve Default Profile](actions/retrieve-default-profile.md) | read | Retrieves the default project profile from Paradym. |
| [Retrieve Mdoc Credential Template](actions/retrieve-mdoc-credential-template.md) | read | Retrieves an mdoc credential template from Paradym. |
| [Retrieve Mdoc Credential Template JSON Schema](actions/retrieve-mdoc-credential-template-json-schema.md) | read | Retrieves an mdoc credential template JSON schema from Paradym. |
| [Update Default Profile](actions/update-default-profile.md) | update | Updates the default project profile in Paradym. |
| [Update Mdoc Credential Template](actions/update-mdoc-credential-template.md) | update | Updates an mdoc credential template in Paradym. |

### Presentation Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Presentation Template](actions/create-presentation-template.md) | create | Creates a presentation template in Paradym. |
| [List Presentation Templates](actions/list-presentation-templates.md) | read | Retrieves presentation templates from Paradym. |
| [Retrieve Presentation Template](actions/retrieve-presentation-template.md) | read | Retrieves a presentation template from Paradym. |
| [Update Presentation Template](actions/update-presentation-template.md) | update | Updates a presentation template in Paradym. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Paradym. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Paradym. |

### Sd-jwt Vc Credential Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sd-Jwt Vc Credential Template](actions/create-sd-jwt-vc-credential-template.md) | create | Creates an SD-JWT VC credential template in Paradym. |
| [List Sd-Jwt Vc Credential Templates](actions/list-sd-jwt-vc-credential-templates.md) | read | Retrieves SD-JWT VC credential templates from Paradym. |
| [Retrieve Sd-Jwt Vc Credential Template](actions/retrieve-sd-jwt-vc-credential-template.md) | read | Retrieves an SD-JWT VC credential template from Paradym. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Paradym. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Paradym. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Paradym. |

