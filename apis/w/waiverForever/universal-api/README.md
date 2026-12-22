# <img src="https://images.mindcloud.co/apps/icons/waiver_1774028429747.png" alt="WaiverForever logo" width="28" height="28"> WaiverForever: Universal API

Create, sign, and manage digital waivers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/waiverForever/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.waiverforever.com
- **Vendor API docs:** https://docs.waiverforever.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from WaiverForever. |
| [Request Waiver](actions/request-waiver.md) | create | Creates a waiver request link from a WaiverForever template. |

### Template Prefill Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Template Prefill Link](actions/generate-template-prefill-link.md) | create | Creates a prefilled template link in WaiverForever. |

### Template Prefill Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Prefill Schema](actions/get-template-prefill-schema.md) | read | Retrieves a template prefill schema from WaiverForever. |

### Template Sample Waiver

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sample Waiver](actions/get-sample-waiver.md) | read | Retrieves a sample waiver from a WaiverForever template. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user info from WaiverForever. |

### Waiver

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Waiver](actions/accept-waiver.md) | update | Accepts a waiver in WaiverForever. |
| [Get Signed Waiver](actions/get-signed-waiver.md) | read | Retrieves a signed waiver from WaiverForever. |
| [Get Tracking Waiver](actions/get-tracking-waiver.md) | read | Retrieves a waiver from WaiverForever by tracking ID. |
| [Update Waiver Note](actions/update-waiver-note.md) | update | Updates a waiver note in WaiverForever. |

### Waiver Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Waiver Request](actions/create-waiver-request.md) | create | Creates a waiver request in WaiverForever. |
| [Edit Waiver Request](actions/edit-waiver-request.md) | update | Updates a waiver request in WaiverForever. |
| [Get Waiver Request](actions/get-waiver-request.md) | read | Retrieves a waiver request from WaiverForever. |
| [List Waiver Requests](actions/list-waiver-requests.md) | read | Retrieves waiver requests from WaiverForever. |

### Waiver Request Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Requests via Email](actions/send-requests-via-email.md) | create | Sends waiver requests by email from WaiverForever. |

### Waiver Request Prefill Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Waiver Request Prefill Schema](actions/get-waiver-request-prefill-schema.md) | read | Retrieves a waiver request prefill schema from WaiverForever. |

### Waiver Request Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Waiver Request Tracking Info](actions/get-waiver-request-tracking-info.md) | read | Retrieves waiver request tracking info from WaiverForever. |

### Waiver Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search Waivers](actions/search-waivers.md) | read | Finds waivers in WaiverForever by search criteria. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves webhook subscriptions from WaiverForever. |
| [Subscribe an Event](actions/subscribe-an-event.md) | create | Creates a webhook subscription in WaiverForever. |
| [Unsubscribe an Event](actions/unsubscribe-an-event.md) | delete | Deletes a webhook subscription from WaiverForever. |

