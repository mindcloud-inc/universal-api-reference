# <img src="https://images.mindcloud.co/apps/icons/sempico-icon_1778273729790.jpeg" alt="Sempico Solutions SMS logo" width="28" height="28"> Sempico Solutions SMS: Universal API

Sempico Solutions SMS provides REST API access for sending SMS messages, querying sent-message information, managing recipient groups, and maintaining personal blacklist entries for Gatum/Sempico messaging accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sempicoSolutionsSMS/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sempico.solutions/
- **Vendor API docs:** https://restapi.gatum.io/desc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read |  |

### Blacklisted Number

| Action | Operation | Description |
| --- | --- | --- |
| [Add Numbers to Blacklist](actions/add-numbers-to-blacklist.md) | create |  |
| [Delete Blacklist Numbers](actions/delete-blacklist-numbers.md) | delete |  |

### Bulk Sms Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Groups](actions/delete-groups.md) | delete |  |
| [List Groups](actions/list-groups.md) | read |  |

### Group Number

| Action | Operation | Description |
| --- | --- | --- |
| [Add Numbers to Group](actions/add-numbers-to-group.md) | create |  |
| [Delete Group Numbers](actions/delete-group-numbers.md) | delete |  |
| [Search Group Numbers](actions/search-group-numbers.md) | read |  |

### Sent Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sent SMS](actions/search-sent-sms.md) | read |  |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create |  |

