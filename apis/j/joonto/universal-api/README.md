# <img src="https://images.mindcloud.co/apps/icons/joonto_1775138824176.png" alt="Joonto logo" width="28" height="28"> Joonto: Universal API

Mobile phone cloud platform for your business.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/joonto/latest
- **Category:** Support / Contact Center
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://joonto.com
- **Vendor API docs:** https://api.joonto.com/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List SMS Contacts](actions/list-sms-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joonto/actions/list-sms-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Details](actions/get-call-details.md) | read |  |
| [Get Calls Leaderboard](actions/get-calls-leaderboard.md) | read |  |
| [Get Dashboard Call Summary](actions/get-dashboard-call-summary.md) | read |  |
| [List Live Calls](actions/list-live-calls.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar Image By Contact](actions/get-avatar-image-by-contact.md) | read |  |
| [List SMS Contacts](actions/list-sms-contacts.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS By User And Phone Number](actions/get-sms-by-user-and-phone-number.md) | read |  |
| [Get SMS Details](actions/get-sms-details.md) | read |  |
| [List New SMS By User](actions/list-new-sms-by-user.md) | read |  |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller Name](actions/get-caller-name.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar Image By User Email](actions/get-avatar-image-by-user-email.md) | read |  |
| [Get Current User](actions/get-current-user.md) | read |  |

