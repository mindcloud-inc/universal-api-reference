# <img src="https://images.mindcloud.co/apps/icons/idd-oh-xn-z-d-1774551290463_1774551296537.png" alt="SimpleCert logo" width="28" height="28"> SimpleCert: Universal API

Create, send, and store certificates and recipients

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/simpleCert/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://simplecert.net
- **Vendor API docs:** https://simplecert.readme.io/reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleCert/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Allowed Recipient Count](actions/get-allowed-recipient-count.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve API Key](actions/retrieve-api-key.md) | create |  |

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [List Certificates](actions/list-certificates.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create |  |
| [List Project Recipients](actions/list-project-recipients.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

