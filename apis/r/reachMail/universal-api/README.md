# <img src="https://images.mindcloud.co/apps/icons/reach-mail_1774988663604.png" alt="ReachMail logo" width="28" height="28"> ReachMail: Universal API

ReachMail is an email marketing platform for managing audiences, recipients, mailings, automations, reports, tags, and webhook-driven engagement workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reachMail/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reachmail.com
- **Vendor API docs:** https://services.reachmail.net/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reachMail/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from ReachMail. |

