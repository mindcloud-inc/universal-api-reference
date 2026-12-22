# <img src="https://images.mindcloud.co/apps/icons/waiver-file_1774029610631.png" alt="WaiverFile logo" width="28" height="28"> WaiverFile: Universal API

Collect waivers, manage events, and sync WaiverFile data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/waiverFile/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 45
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.waiverfile.com
- **Vendor API docs:** https://api.waiverfile.com/swagger/ui/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site Details](actions/get-site-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-site-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (45)

### Check-in Sample

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample New Check-Ins](actions/list-sample-new-check-ins.md) | read | Retrieves sample new check-ins from WaiverFile. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in WaiverFile. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from WaiverFile. |
| [List Events by Category](actions/list-events-by-category.md) | read | Retrieves events from WaiverFile by category. |
| [List Events by Date Range](actions/list-events-by-date-range.md) | read | Retrieves events from WaiverFile by date range. |
| [List Upcoming Events](actions/list-upcoming-events.md) | read | Retrieves upcoming events from WaiverFile. |
| [List Waivers for Event](actions/list-waivers-for-event.md) | read | Retrieves waivers for an event from WaiverFile. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in WaiverFile. |
| [Upsert Event](actions/upsert-event.md) | update | Creates or updates an event in WaiverFile. |

### Event Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Category](actions/create-event-category.md) | create | Creates a new event category in WaiverFile. |
| [Delete Event Category](actions/delete-event-category.md) | delete | Deletes an existing event category from WaiverFile. |
| [List Event Categories](actions/list-event-categories.md) | read | Retrieves event categories from WaiverFile. |
| [Update Event Category](actions/update-event-category.md) | update | Updates an existing event category in WaiverFile. |

### Event Manager

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Event Managers](actions/invite-event-managers.md) | create | Invites event managers to an event in WaiverFile. |
| [Remove Event Managers](actions/remove-event-managers.md) | delete | Removes event managers from an event in WaiverFile. |

### Event Sample

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample New Events](actions/list-sample-new-events.md) | read | Retrieves sample new events from WaiverFile. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Event Service](actions/ping-event-service.md) | read | Checks whether WaiverFile's event service is live. |
| [Ping Service](actions/ping-service.md) | read | Checks whether the WaiverFile service is live. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Details](actions/get-site-details.md) | read | Retrieves site details from WaiverFile. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Edit Check-In Subscription](actions/create-edit-check-in-subscription.md) | create | Creates an edit check-in subscription in WaiverFile. |
| [Create Edit Event Subscription](actions/create-edit-event-subscription.md) | create | Creates an edit event subscription in WaiverFile. |
| [Create Edit Waiver Subscription](actions/create-edit-waiver-subscription.md) | create | Creates an edit waiver subscription in WaiverFile. |
| [Create New Check-In Subscription](actions/create-new-check-in-subscription.md) | create | Creates a new check-in subscription in WaiverFile. |
| [Create New Event Subscription](actions/create-new-event-subscription.md) | create | Creates a new event subscription in WaiverFile. |
| [Create New Waiver Subscription](actions/create-new-waiver-subscription.md) | create | Creates a new waiver subscription in WaiverFile. |
| [Delete Edit Check-In Subscription](actions/delete-edit-check-in-subscription.md) | delete | Deletes an edit check-in subscription from WaiverFile. |
| [Delete Edit Event Subscription](actions/delete-edit-event-subscription.md) | delete | Deletes an edit event subscription from WaiverFile. |
| [Delete Edit Waiver Subscription](actions/delete-edit-waiver-subscription.md) | delete | Deletes an edit waiver subscription from WaiverFile. |
| [Delete New Check-In Subscription](actions/delete-new-check-in-subscription.md) | delete | Deletes a new check-in subscription from WaiverFile. |
| [Delete New Event Subscription](actions/delete-new-event-subscription.md) | delete | Deletes a new event subscription from WaiverFile. |
| [Delete New Waiver Subscription](actions/delete-new-waiver-subscription.md) | delete | Deletes a new waiver subscription from WaiverFile. |
| [List Opted-Out SMS Subscribers by Date](actions/list-opted-out-sms-subscribers-by-date.md) | read | Retrieves opted-out SMS subscribers from WaiverFile by opt-out date. |
| [List SMS Subscribers by Date](actions/list-sms-subscribers-by-date.md) | read | Retrieves SMS subscribers from WaiverFile by opt-in date. |

### Waiver

| Action | Operation | Description |
| --- | --- | --- |
| [Get Waiver](actions/get-waiver.md) | read | Retrieves a waiver from WaiverFile. |
| [Get Waiver Data Count](actions/get-waiver-data-count.md) | read | Retrieves waiver data count from WaiverFile. |
| [Get Waiver Page Count by Date Range](actions/get-waiver-page-count-by-date-range.md) | read | Retrieves waiver page count from WaiverFile by date range. |
| [Get Waiver PDF](actions/get-waiver-pdf.md) | read | Retrieves a waiver PDF from WaiverFile. |
| [Get Waivers by Reference ID](actions/get-waivers-by-reference-id.md) | read | Finds waivers in WaiverFile by reference ID. |
| [List Waiver Data](actions/list-waiver-data.md) | read | Retrieves waiver data from WaiverFile. |
| [List Waivers by Date Range](actions/list-waivers-by-date-range.md) | read | Retrieves waivers from WaiverFile by date range. |
| [Search Waivers](actions/search-waivers.md) | read | Finds waivers in WaiverFile. |

### Waiver Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Waiver Forms](actions/list-active-waiver-forms.md) | read | Retrieves active waiver forms from WaiverFile. |
| [List All Waiver Forms](actions/list-all-waiver-forms.md) | read | Retrieves all waiver forms from WaiverFile. |

### Waiver Sample

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Edited Waivers](actions/list-sample-edited-waivers.md) | read | Retrieves sample edited waivers from WaiverFile. |
| [List Sample New Waivers](actions/list-sample-new-waivers.md) | read | Retrieves sample new waivers from WaiverFile. |

