# <img src="https://images.mindcloud.co/apps/icons/e-cal_1776700203498.png" alt="ECAL logo" width="28" height="28"> ECAL: Universal API

ECAL provides API access for managing calendars, events, private subscriber events, subscribers, and partner sub-accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eCAL/latest
- **Category:** Productivity / Scheduling
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ecal.com
- **Vendor API docs:** https://docs.ecal.com/reference/apiv2.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new sub-account in ECAL. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves sub-accounts from ECAL. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in ECAL. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from ECAL. |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar from ECAL by ID. |
| [Get Calendar By Reference](actions/get-calendar-by-reference.md) | read | Retrieves a calendar from ECAL by reference. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from ECAL. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in ECAL. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Events By Reference Type](actions/bulk-update-events-by-reference-type.md) | update | Updates ECAL events by reference type. |
| [Create Event](actions/create-event.md) | create | Creates a new event in ECAL. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an ECAL event by ID or reference. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from ECAL by ID. |
| [List Events](actions/list-events.md) | read | Retrieves events from ECAL. |
| [Update Event](actions/update-event.md) | update | Updates an ECAL event by ID or reference. |

### Private Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch Private Events](actions/create-batch-private-events.md) | create | Creates batch private events in ECAL. |
| [Create Private Event](actions/create-private-event.md) | create | Creates a private event for an ECAL subscriber. |
| [Delete Batch Private Events](actions/delete-batch-private-events.md) | delete | Deletes batch private events from ECAL. |
| [Delete Private Event](actions/delete-private-event.md) | delete | Deletes a subscriber's private ECAL event. |
| [List Batch Private Events By Reference Type](actions/list-batch-private-events-by-reference-type.md) | read | Retrieves batch private events by ECAL reference type. |
| [List Batch Private Events By Subscriber](actions/list-batch-private-events-by-subscriber.md) | read | Retrieves batch private events for one ECAL subscriber. |
| [List Batch Private Events By Subscriber And Reference Type](actions/list-batch-private-events-by-subscriber-and-reference-type.md) | read | Retrieves batch private events by subscriber and reference type. |
| [List Private Events](actions/list-private-events.md) | read | Retrieves a subscriber's private events from ECAL. |
| [Search Batch Private Events By IDs](actions/search-batch-private-events-by-ids.md) | read | Finds batch private ECAL events by event IDs. |
| [Update Private Event](actions/update-private-event.md) | update | Updates a subscriber's private ECAL event. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber By ECAL ID](actions/get-subscriber-by-ecal-id.md) | read | Retrieves an ECAL subscriber by ECAL ID. |
| [Get Subscriber By Email](actions/get-subscriber-by-email.md) | read | Retrieves an ECAL subscriber by email address. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | delete | Unsubscribes a subscriber from ECAL. |

### Subscriber Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Subscriptions](actions/add-subscriber-subscriptions.md) | update | Adds calendar subscriptions to an ECAL subscriber. |
| [Remove Subscriber Subscriptions](actions/remove-subscriber-subscriptions.md) | update | Removes calendar subscriptions from an ECAL subscriber. |

