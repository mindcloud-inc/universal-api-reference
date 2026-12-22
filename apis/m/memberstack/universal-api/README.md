# <img src="https://images.mindcloud.co/apps/icons/memberstack_1773340021081.png" alt="Memberstack logo" width="28" height="28"> Memberstack: Universal API

Manage Memberstack members, plans, and secured content access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/memberstack/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.memberstack.com
- **Vendor API docs:** https://developers.memberstack.com/admin-rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Data Tables](actions/list-data-tables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/list-data-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Member Token](actions/verify-member-token.md) | read |  |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Table](actions/get-data-table.md) | read |  |
| [List Data Tables](actions/list-data-tables.md) | read |  |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create |  |
| [Delete Member](actions/delete-member.md) | delete |  |
| [Get Member](actions/get-member.md) | read |  |
| [List Members](actions/list-members.md) | read |  |
| [Update Member](actions/update-member.md) | update |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Free Plan to Member](actions/add-free-plan-to-member.md) | create |  |
| [Remove Free Plan from Member](actions/remove-free-plan-from-member.md) | delete |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Record](actions/create-data-record.md) | create |  |
| [Delete Data Record](actions/delete-data-record.md) | delete |  |
| [Query Data Records](actions/query-data-records.md) | read |  |
| [Update Data Record](actions/update-data-record.md) | update |  |

