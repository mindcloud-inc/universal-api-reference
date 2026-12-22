# <img src="https://images.mindcloud.co/apps/icons/id-eq-m-rl-ln-logos_1774299523539.png" alt="Ship24 logo" width="28" height="28"> Ship24: Universal API

Track shipments, search tracking results, manage trackers, and inspect supported couriers with Ship24's Tracking API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ship24/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ship24.com
- **Vendor API docs:** https://docs.ship24.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Couriers](actions/list-couriers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ship24/actions/list-couriers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Courier

| Action | Operation | Description |
| --- | --- | --- |
| [List Couriers](actions/list-couriers.md) | read | Retrieves all available couriers from Ship24. |

### Tracker

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Trackers](actions/bulk-create-trackers.md) | create | Creates multiple new trackers in Ship24. |
| [Create Tracker](actions/create-tracker.md) | create | Creates a new tracker in Ship24. |
| [Get Tracker By Client Tracker ID](actions/get-tracker-by-client-tracker-id.md) | read | Retrieves a tracker by client tracker ID from Ship24. |
| [Get Tracker By Tracker ID](actions/get-tracker-by-tracker-id.md) | read | Retrieves a tracker by tracker ID from Ship24. |
| [List Trackers](actions/list-trackers.md) | read | Retrieves existing shipment trackers from Ship24. |
| [Update Tracker](actions/update-tracker.md) | update | Updates an existing tracker in Ship24. |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracker And Get Results](actions/create-tracker-and-get-results.md) | create | Creates a tracker and retrieves tracking results in Ship24. |

### Tracking Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracker Results By Client Tracker ID](actions/get-tracker-results-by-client-tracker-id.md) | read | Retrieves tracking results by client tracker ID in Ship24. |
| [Get Tracker Results By Tracker ID](actions/get-tracker-results-by-tracker-id.md) | read | Retrieves tracking results for a Ship24 tracker ID. |
| [Get Tracker Results By Tracking Number](actions/get-tracker-results-by-tracking-number.md) | read | Retrieves tracker results by tracking number in Ship24. |
| [Get Tracking Results by Tracking Number](actions/get-tracking-results-by-tracking-number.md) | read | Retrieves tracking results by tracking number from Ship24. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [Resend Tracker Webhook Events](actions/resend-tracker-webhook-events.md) | create | Resends webhook events for an existing Ship24 tracker. |

