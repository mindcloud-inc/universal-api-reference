# <img src="https://images.mindcloud.co/apps/icons/push-alert_1774304314418.png" alt="PushAlert logo" width="28" height="28"> PushAlert: Universal API

Send, segment, and automate web push notifications

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pushAlert/latest
- **Category:** Marketing
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pushalert.co
- **Vendor API docs:** https://pushalert.co/documentation/rest-api-v2/web-push

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Segments](actions/get-all-segments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-all-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Abandoned Cart Notification](actions/delete-abandoned-cart-notification.md) | delete |  |
| [Schedule Abandoned Cart Notification](actions/schedule-abandoned-cart-notification.md) | create |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Track Subscriber Event](actions/track-subscriber-event.md) | create |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Scheduled Notification](actions/delete-scheduled-notification.md) | delete |  |
| [Get Notification Info](actions/get-notification-info.md) | read |  |
| [Send Notification](actions/send-notification.md) | create |  |
| [Send Notification To Segment](actions/send-notification-to-segment.md) | create |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Track Order Shipment](actions/track-order-shipment.md) | update |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Update Product Alerts](actions/update-product-alerts.md) | update |  |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscribers To Segment](actions/add-subscribers-to-segment.md) | update |  |
| [Create Segment](actions/create-segment.md) | create |  |
| [Delete Segment](actions/delete-segment.md) | delete |  |
| [Get All Segments](actions/get-all-segments.md) | read |  |
| [Remove Subscribers From Segment](actions/remove-subscribers-from-segment.md) | update |  |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Attributes](actions/add-subscriber-attributes.md) | update |  |
| [Get Subscriber Attributes](actions/get-subscriber-attributes.md) | read |  |

