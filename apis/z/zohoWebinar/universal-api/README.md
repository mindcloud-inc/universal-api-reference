# <img src="https://images.mindcloud.co/apps/icons/unnamed_1775229955398.jpeg" alt="Zoho Webinar logo" width="28" height="28"> Zoho Webinar: Universal API

Manage webinars, registrations, attendees, and engagement reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoWebinar/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webinar.zoho.com/
- **Vendor API docs:** https://www.zoho.com/webinar/api/authentication.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Details](actions/get-organization-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWebinar/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Attendees Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendees Report](actions/get-attendees-report.md) | read | Retrieves attendee report entries from Zoho Webinar. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from Zoho Webinar. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization and user details from Zoho Webinar. |

### Poll

| Action | Operation | Description |
| --- | --- | --- |
| [Create Poll](actions/create-poll.md) | create | Creates a new webinar poll in Zoho Webinar. |
| [Delete Poll](actions/delete-poll.md) | delete | Deletes an existing webinar poll from Zoho Webinar. |
| [List Polls](actions/list-polls.md) | read | Retrieves webinar polls from Zoho Webinar. |
| [Update Poll](actions/update-poll.md) | update | Updates an existing webinar poll in Zoho Webinar. |

### Polls Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Polls Report](actions/get-polls-report.md) | read | Retrieves poll report entries from Zoho Webinar. |

### Question Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Questions Report](actions/get-questions-report.md) | read | Retrieves question report entries from Zoho Webinar. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recording](actions/get-recording.md) | read | Retrieves recording details from Zoho Webinar. |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from Zoho Webinar by session type. |

### Registrant

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Register Webinar](actions/bulk-register-webinar.md) | create | Creates webinar registrations in Zoho Webinar in bulk. |
| [List Webinar Registrations](actions/list-webinar-registrations.md) | read | Retrieves webinar registrations from Zoho Webinar. |

### Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zones from Zoho Webinar. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves user details from Zoho Webinar. |
| [List Users](actions/list-users.md) | read | Retrieves users from Zoho Webinar. |

### Webinar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webinar](actions/create-webinar.md) | create | Creates a new webinar in Zoho Webinar. |
| [Delete Webinar](actions/delete-webinar.md) | delete | Deletes an existing webinar from Zoho Webinar. |
| [Get Webinar](actions/get-webinar.md) | read | Retrieves webinar details from Zoho Webinar. |
| [List Webinars](actions/list-webinars.md) | read | Retrieves webinars from Zoho Webinar by list type. |
| [Update Webinar](actions/update-webinar.md) | update | Updates an existing webinar in Zoho Webinar. |

### Webinar Attendee Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webinar Attendee Report](actions/get-webinar-attendee-report.md) | read | Retrieves webinar attendee report entries from Zoho Webinar. |

