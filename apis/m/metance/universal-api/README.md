# <img src="https://images.mindcloud.co/apps/icons/metance_1776966611702.png" alt="Metance logo" width="28" height="28"> Metance: Universal API

Connect Metance to read workspace dashboards, sessions, content, topics, folders, content sets, company data, and files from your corporate memory workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/metance/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.metance.com
- **Vendor API docs:** https://api.metance.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Company](actions/get-current-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content Types](actions/get-content-types.md) | read | Retrieves content types from the current Metance workspace. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Company](actions/get-current-company.md) | read | Retrieves the current company from Metance. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files from the current Metance workspace. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folders](actions/get-folders.md) | read | Retrieves folders from the current Metance workspace. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content By ID](actions/get-content-by-id.md) | read | Retrieves content from Metance by ID. |
| [Get Content By URL](actions/get-content-by-url.md) | read | Retrieves content from Metance by URL. |
| [Get Section Contents](actions/get-section-contents.md) | read | Retrieves contents from a specific Metance section. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topics](actions/get-topics.md) | read | Retrieves topics from the current Metance workspace. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Session](actions/get-current-session.md) | read | Retrieves the current session from Metance. |

