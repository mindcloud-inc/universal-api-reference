# <img src="https://images.mindcloud.co/apps/icons/mailform_1777563797055.png" alt="Mailform logo" width="28" height="28"> Mailform: Universal API

Send physical mail and manage API orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailform/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mailform.io/
- **Vendor API docs:** https://www.mailform.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order](actions/get-order.md) | read |  |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate](actions/get-rate.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Teams](actions/get-all-teams.md) | read |  |
| [Get Team](actions/get-team.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

