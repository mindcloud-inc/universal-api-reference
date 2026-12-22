# <img src="https://images.mindcloud.co/apps/icons/a194bf2f-a678-4609-b5d3-d4f0f469059b_1780948216899.png" alt="AnyDB logo" width="28" height="28"> AnyDB: Universal API

Manage AnyDB teams, databases, records, shares, and webhooks through AnyDB's external integration API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anyDB/latest
- **Category:** IT Operations / Database
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.anydb.io/
- **Vendor API docs:** https://www.anydb.com/support/integrations/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key And Email](actions/validate-api-key-and-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/validate-api-key-and-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Upload](actions/complete-upload.md) | update | Completes an attachment upload in AnyDB. |
| [Get Download URL](actions/get-download-url.md) | read | Retrieves a download URL for an AnyDB attachment. |
| [Get Upload URL](actions/get-upload-url.md) | read | Retrieves a direct upload URL for AnyDB attachments. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [List Databases For Team](actions/list-databases-for-team.md) | read | Retrieves databases for a team in AnyDB. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in AnyDB. |
| [Duplicate Record](actions/duplicate-record.md) | create | Creates a duplicate record in AnyDB. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from AnyDB by ID. |
| [List Records](actions/list-records.md) | read | Retrieves records from AnyDB with optional filters and pagination. |
| [Remove Record From Parents](actions/remove-record-from-parents.md) | delete | Removes a record from parent records in AnyDB. |
| [Search Records](actions/search-records.md) | read | Finds records in AnyDB by search text. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in AnyDB. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key And Email](actions/validate-api-key-and-email.md) | read | Validates API key and email in AnyDB. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams for the authenticated AnyDB user. |

