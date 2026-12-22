# <img src="https://images.mindcloud.co/apps/icons/lets-calendar_1774640610042.png" alt="Let's Calendar logo" width="28" height="28"> Let's Calendar: Universal API

Create, send, and track calendar invite campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/letsCalendar/latest
- **Category:** Marketing
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.letscalendar.com/
- **Vendor API docs:** https://panel.letscalendar.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Senders](actions/list-senders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/letsCalendar/actions/list-senders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Attendees](actions/list-campaign-attendees.md) | read | Retrieves campaign attendees from Let's Calendar. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Let's Calendar. |
| [Get Campaign Details](actions/get-campaign-details.md) | read | Retrieves campaign details from Let's Calendar. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaign records from Let's Calendar. |
| [Stop Campaign](actions/stop-campaign.md) | update | Stops an active campaign in Let's Calendar. |
| [Toggle Campaign Automation Status](actions/toggle-campaign-automation-status.md) | update | Updates campaign automation status in Let's Calendar. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Let's Calendar. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Multiple Contacts to Campaign](actions/add-multiple-contacts-to-campaign.md) | create | Adds multiple contacts to a campaign in Let's Calendar. |
| [Add Single Contact to Campaign](actions/add-single-contact-to-campaign.md) | create | Adds a contact to a campaign in Let's Calendar. |
| [Export Campaign Contacts](actions/export-campaign-contacts.md) | read | Exports campaign contacts from Let's Calendar. |
| [Upload Campaign Contacts](actions/upload-campaign-contacts.md) | create | Uploads campaign contacts to Let's Calendar from CSV or Excel. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled Invites](actions/cancel-scheduled-invites.md) | update | Cancels scheduled invites in Let's Calendar. |
| [Schedule Calendar Invites](actions/schedule-calendar-invites.md) | create | Schedules calendar invites in Let's Calendar. |
| [Send Calendar Invites](actions/send-calendar-invites.md) | create | Sends calendar invites to attendees in Let's Calendar. |
| [Update Campaign Invites](actions/update-campaign-invites.md) | update | Updates and sends calendar invites in Let's Calendar. |

### Sender Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Senders](actions/list-senders.md) | read | Retrieves sender emails from Let's Calendar. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Timezones](actions/list-timezones.md) | read | Retrieves available timezones from Let's Calendar. |

