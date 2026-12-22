# <img src="https://images.mindcloud.co/apps/icons/web-change-detector_1774895514891.png" alt="WebChange Detector logo" width="28" height="28"> WebChange Detector: Universal API

Monitor websites for visual changes, compare screenshots, manage groups and URLs, and receive alerts and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webChangeDetector/latest
- **Category:** IT Operations / Observability
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webchangedetector.com/
- **Vendor API docs:** https://api.webchangedetector.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webChangeDetector/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Add URLs To Group](actions/add-urls-to-group.md) | update | Adds URLs to a group in WebChange Detector. |
| [Create Group](actions/create-group.md) | create | Creates a new group in WebChange Detector. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from WebChange Detector. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from WebChange Detector. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from WebChange Detector. |
| [Remove URLs From Group](actions/remove-urls-from-group.md) | update | Removes URLs from a group in WebChange Detector. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in WebChange Detector. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create URL](actions/create-url.md) | create | Creates a new URL in WebChange Detector. |
| [Delete URL](actions/delete-url.md) | delete | Deletes an existing URL from WebChange Detector. |
| [Get URL](actions/get-url.md) | read | Retrieves a URL from WebChange Detector. |
| [List Group URLs](actions/list-group-urls.md) | read | Retrieves URLs for a group from WebChange Detector. |
| [List URLs](actions/list-urls.md) | read | Retrieves URLs from WebChange Detector. |
| [Update URL](actions/update-url.md) | update | Updates an existing URL in WebChange Detector. |

### Service Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from WebChange Detector. |
| [Get Account Stats](actions/get-account-stats.md) | read | Retrieves aggregated account statistics from WebChange Detector. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in WebChange Detector. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from WebChange Detector. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from WebChange Detector. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from WebChange Detector. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in WebChange Detector. |

