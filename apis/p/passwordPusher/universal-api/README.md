# <img src="https://images.mindcloud.co/apps/icons/password-pusher_1776349070617.png" alt="Password Pusher logo" width="28" height="28"> Password Pusher: Universal API

Create, retrieve, audit, and manage secure one-way pushes and two-way sensitive-information requests with Password Pusher API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/passwordPusher/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eu.pwpush.com
- **Vendor API docs:** https://eu.pwpush.com/help/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passwordPusher/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of workspaces from Password Pusher. |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read | Retrieves API version and feature details from Password Pusher. |

### Push

| Action | Operation | Description |
| --- | --- | --- |
| [Create Push](actions/create-push.md) | create | Creates a secure push in Password Pusher. |
| [Expire Push](actions/expire-push.md) | delete | Expires an existing push in Password Pusher. |
| [List Active Pushes](actions/list-active-pushes.md) | read | Retrieves active pushes from Password Pusher. |
| [List Expired Pushes](actions/list-expired-pushes.md) | read | Retrieves expired pushes from Password Pusher. |
| [Retrieve Push](actions/retrieve-push.md) | read | Retrieves a push payload from Password Pusher. |

### Push Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Push Audit Log](actions/get-push-audit-log.md) | read | Retrieves a push audit log from Password Pusher. |

### Push Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Push](actions/preview-push.md) | read | Retrieves a push URL preview from Password Pusher. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Close Request](actions/close-request.md) | delete | Closes an existing request in Password Pusher. |
| [Create Request](actions/create-request.md) | create | Creates a secure request in Password Pusher. |
| [List Active Requests](actions/list-active-requests.md) | read | Retrieves active requests from Password Pusher. |
| [List Closed Requests](actions/list-closed-requests.md) | read | Retrieves closed requests from Password Pusher. |
| [List Open Requests](actions/list-open-requests.md) | read | Retrieves open requests from Password Pusher. |
| [List Ready Requests](actions/list-ready-requests.md) | read | Retrieves ready requests from Password Pusher. |
| [Retrieve Request](actions/retrieve-request.md) | read | Retrieves a request response from Password Pusher. |

### Request Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request Audit Log](actions/get-request-audit-log.md) | read | Retrieves a request audit log from Password Pusher. |

### Request Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Request](actions/preview-request.md) | read | Retrieves a request URL preview from Password Pusher. |

### Request Response

| Action | Operation | Description |
| --- | --- | --- |
| [Respond To Request](actions/respond-to-request.md) | update | Responds to an open request in Password Pusher. |

