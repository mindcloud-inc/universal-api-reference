# <img src="https://images.mindcloud.co/apps/icons/zoho-meeting_1773940914210.png" alt="Zoho Meeting logo" width="28" height="28"> Zoho Meeting: Universal API

Zoho Meeting is Zoho's meetings and webinars platform. This wrapper covers Zoho Meeting's OAuth 2.0 API for managing organization context, license details, meetings, and webinars.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoMeeting/latest
- **Category:** Communication / Video Communications
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/meeting/
- **Vendor API docs:** https://www.zoho.com/meeting/api-integration.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Details](actions/get-current-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoMeeting/actions/get-current-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webinar Registrations](actions/create-webinar-registrations.md) | create | Creates webinar registrations in bulk in Zoho Meeting. |
| [List Webinar Registrations](actions/list-webinar-registrations.md) | read | Retrieves webinar registrations from Zoho Meeting. |

### Meetings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create | Creates a new meeting in Zoho Meeting. |
| [Delete Meeting](actions/delete-meeting.md) | delete | Deletes an existing meeting from Zoho Meeting. |
| [Get Meeting Details](actions/get-meeting-details.md) | read | Retrieves meeting details from Zoho Meeting. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from Zoho Meeting. |
| [Update Meeting](actions/update-meeting.md) | update | Updates an existing meeting in Zoho Meeting. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current License Details](actions/get-current-license-details.md) | read | Retrieves current license details from Zoho Meeting. |
| [Get Current User Details](actions/get-current-user-details.md) | read | Retrieves current user details from Zoho Meeting. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webinar](actions/create-webinar.md) | create | Creates a new webinar in Zoho Meeting. |
| [Delete Webinar](actions/delete-webinar.md) | delete | Deletes an existing webinar from Zoho Meeting. |
| [Get Webinar Details](actions/get-webinar-details.md) | read | Retrieves webinar details from Zoho Meeting. |
| [List Webinars](actions/list-webinars.md) | read | Retrieves webinars from Zoho Meeting. |
| [Update Webinar](actions/update-webinar.md) | update | Updates an existing webinar in Zoho Meeting. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves user details from Zoho Meeting. |
| [List Users](actions/list-users.md) | read | Retrieves users from Zoho Meeting. |

