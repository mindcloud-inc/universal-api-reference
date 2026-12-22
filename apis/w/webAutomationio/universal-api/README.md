# <img src="https://images.mindcloud.co/apps/icons/web-automationio_1775499776245.png" alt="WebAutomation.io logo" width="28" height="28"> WebAutomation.io: Universal API

WebAutomation.io REST API wrapper for extractors, sessions, scraping, and extractor configuration using HTTP Basic auth.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webAutomationio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webautomation.io
- **Vendor API docs:** https://webautomation.io/api/redoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Extractors](actions/list-extractors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webAutomationio/actions/list-extractors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read | Gets details for a specific extractor session. |
| [List Sessions](actions/list-sessions.md) | read | Lists all extractor sessions in your account. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Data](actions/get-session-data.md) | read | Gets extracted results for a specific session. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Extractor](actions/activate-extractor.md) | update | Activates a specific extractor for use. |
| [Add Starter Links](actions/add-starter-links.md) | create | Replaces an extractor's starter links with a new list. |
| [Delete Starter Links](actions/delete-starter-links.md) | delete | Deletes all starter links from a specific extractor. |
| [List Extractor Domains](actions/list-extractor-domains.md) | read | Lists domains configured for a specific extractor. |
| [List Extractor Variables](actions/list-extractor-variables.md) | read | Lists variables configured for a specific extractor. |
| [List Extractors](actions/list-extractors.md) | read | Lists all extractors in your WebAutomation account. |
| [List Extractors by Domain](actions/list-extractors-by-domain.md) | read | Lists extractors that match a specific domain. |
| [List Starter Links](actions/list-starter-links.md) | read | Lists starter links configured for a specific extractor. |
| [Update Extractor Variables](actions/update-extractor-variables.md) | update | Updates one variable value for a specific extractor. |

