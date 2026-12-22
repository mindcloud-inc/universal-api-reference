# <img src="https://images.mindcloud.co/apps/icons/knack_1773425496533.png" alt="Knack logo" width="28" height="28"> Knack: Universal API

Build databases, portals, and workflows with Knack

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/knack/latest
- **Category:** IT Operations / Database
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.knack.com
- **Vendor API docs:** https://docs.knack.com/v3/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Records](actions/list-records.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/knack/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectKey": "string"
  }
}'
```

## Actions (10)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File Image Asset](actions/upload-file-image-asset.md) | create |  |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create |  |
| [Delete Record](actions/delete-record.md) | delete |  |
| [Get Record By ID](actions/get-record-by-id.md) | read |  |
| [List Records](actions/list-records.md) | read |  |
| [Update Record](actions/update-record.md) | update |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Remote User Login](actions/create-remote-user-login.md) | create |  |

### User Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Account Record](actions/create-user-account-record.md) | create |  |
| [Update User Account Record](actions/update-user-account-record.md) | update |  |
| [Update User Roles On Account](actions/update-user-roles-on-account.md) | update |  |

