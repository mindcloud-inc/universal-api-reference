# <img src="https://images.mindcloud.co/apps/icons/cal_1744049422991.png" alt="Google Calendar logo" width="28" height="28"> Google Calendar: Universal API

Schedule events, share calendars, book time, and coordinate meetings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleCalendar/latest
- **Category:** Productivity / Scheduling
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calendar.google.com/
- **Vendor API docs:** https://developers.google.com/workspace/calendar/api/v3/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCalendar/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Acl Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create ACL Rule](actions/create-acl-rule.md) | create | Creates a new calendar ACL rule in Google Calendar. |
| [Delete ACL Rule](actions/delete-acl-rule.md) | delete | Deletes an existing calendar ACL rule from Google Calendar. |
| [Get ACL Rule](actions/get-acl-rule.md) | read | Retrieves a calendar ACL rule from Google Calendar. |
| [List ACL Rules](actions/list-acl-rules.md) | read | Retrieves calendar ACL rules from Google Calendar. |
| [Update ACL Rule](actions/update-acl-rule.md) | update | Updates an existing calendar ACL rule in Google Calendar. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Add Calendar to List](actions/add-calendar-to-list.md) | create | Adds an existing calendar to the Google Calendar list. |
| [Clear Calendar](actions/clear-calendar.md) | delete | Deletes all events from a primary Google Calendar. |
| [Create Calendar](actions/create-calendar.md) | create | Creates a secondary calendar in Google Calendar. |
| [Get Calendar List Entry](actions/get-calendar-list-entry.md) | read | Retrieves a calendar list entry from Google Calendar. |
| [Get Calendar Metadata](actions/get-calendar-metadata.md) | read | Retrieves calendar metadata from Google Calendar. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendar list entries from Google Calendar. |
| [Patch Calendar List Entry](actions/patch-calendar-list-entry.md) | update | Updates a calendar list entry in Google Calendar. |
| [Remove Calendar from List](actions/remove-calendar-from-list.md) | delete | Removes a calendar from the Google Calendar list. |
| [Update Calendar List Entry](actions/update-calendar-list-entry.md) | update | Updates an existing calendar list entry in Google Calendar. |

### Calendar Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Google Calendar. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Google Calendar. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Google Calendar. |
| [Import Event](actions/import-event.md) | create | Imports a private event copy into Google Calendar. |
| [List Event Instances](actions/list-event-instances.md) | read | Retrieves recurring event instances from Google Calendar. |
| [List Events](actions/list-events.md) | read | Retrieves events from a Google Calendar calendar. |
| [Move Event](actions/move-event.md) | update | Moves an event to another calendar in Google Calendar. |
| [Quick Add Event](actions/quick-add-event.md) | create | Creates an event from text in Google Calendar. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Google Calendar. |

### Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Colors](actions/get-colors.md) | read | Retrieves calendar and event colors from Google Calendar. |

### Free Busy

| Action | Operation | Description |
| --- | --- | --- |
| [Query Free/Busy](actions/query-free-busy.md) | read | Retrieves free/busy information from Google Calendar. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Setting](actions/get-setting.md) | read | Retrieves a calendar setting from Google Calendar. |
| [List Settings](actions/list-settings.md) | read | Retrieves calendar settings from Google Calendar. |

