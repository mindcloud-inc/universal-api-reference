# <img src="https://images.mindcloud.co/apps/icons/images-22_1776368678305.png" alt="Persona logo" width="28" height="28"> Persona: Universal API

Manage identity inquiries, accounts, cases, reports, and transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/persona/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.withpersona.com
- **Vendor API docs:** https://docs.withpersona.com/api-keys

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inquiries](actions/list-inquiries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/persona/actions/list-inquiries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Add Account Tag](actions/add-account-tag.md) | update |  |
| [Create Account](actions/create-account.md) | create |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Redact Account](actions/redact-account.md) | delete |  |
| [Remove Account Tag](actions/remove-account-tag.md) | update |  |
| [Retrieve Account](actions/retrieve-account.md) | read |  |
| [Search Accounts](actions/search-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [List API keys](actions/list-api-keys.md) | read |  |

### Api Log

| Action | Operation | Description |
| --- | --- | --- |
| [List API Logs](actions/list-api-logs.md) | read |  |
| [Retrieve API Log](actions/retrieve-api-log.md) | read |  |

### Case

| Action | Operation | Description |
| --- | --- | --- |
| [List Cases](actions/list-cases.md) | read |  |
| [Search Cases](actions/search-cases.md) | read |  |

### Connect

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read |  |
| [List Share Tokens](actions/list-share-tokens.md) | read |  |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |
| [Retrieve Event](actions/retrieve-event.md) | read |  |

### Importer

| Action | Operation | Description |
| --- | --- | --- |
| [List Importers](actions/list-importers.md) | read |  |

### Inquiry

| Action | Operation | Description |
| --- | --- | --- |
| [List Inquiries](actions/list-inquiries.md) | read |  |

### Inquiry Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Inquiry Sessions](actions/list-inquiry-sessions.md) | read |  |

### Inquiry Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Inquiry Templates](actions/list-inquiry-templates.md) | read |  |
| [Retrieve Inquiry Template](actions/retrieve-inquiry-template.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read |  |

### Rate Limit

| Action | Operation | Description |
| --- | --- | --- |
| [List Rate Limits](actions/list-rate-limits.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read |  |

### User Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [List User Audit Logs](actions/list-user-audit-logs.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Runs](actions/list-workflow-runs.md) | read |  |

