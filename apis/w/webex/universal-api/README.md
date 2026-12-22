# <img src="https://images.mindcloud.co/apps/icons/webex_1777583632020.png" alt="Webex logo" width="28" height="28"> Webex: Universal API

Use Cisco Webex APIs for messaging spaces, messages, memberships, teams, meetings, webhooks, and user profile details.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webex/latest
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.webex.com/
- **Vendor API docs:** https://developer.webex.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Own Details](actions/get-my-own-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webex/actions/get-my-own-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create | Creates a new meeting in Webex. |
| [Delete Meeting](actions/delete-meeting.md) | delete | Deletes an existing meeting from Webex. |
| [Get Meeting](actions/get-meeting.md) | read | Retrieves a specific meeting from Webex. |
| [List Meetings](actions/list-meetings.md) | read | Lists meetings in your Webex account. |
| [Update Meeting](actions/update-meeting.md) | update | Updates an existing meeting in Webex. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Membership](actions/create-membership.md) | create | Creates a new membership in Webex. |
| [Delete Membership](actions/delete-membership.md) | delete | Deletes an existing membership from Webex. |
| [Get Membership](actions/get-membership.md) | read | Retrieves a specific membership from Webex. |
| [List Memberships](actions/list-memberships.md) | read | Lists memberships in your Webex account. |
| [Update Membership](actions/update-membership.md) | update | Updates an existing membership in Webex. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a new message in Webex. |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from Webex. |
| [Get Message](actions/get-message.md) | read | Retrieves a specific message from Webex. |
| [List Messages](actions/list-messages.md) | read | Lists messages in your Webex account. |
| [Update Message](actions/update-message.md) | update | Updates an existing message in Webex. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Own Details](actions/get-my-own-details.md) | read | Retrieves your own profile details from Webex. |

### Room

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in Webex. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from Webex. |
| [Get Room](actions/get-room.md) | read | Retrieves a specific room from Webex. |
| [List Rooms](actions/list-rooms.md) | read | Lists messaging rooms in your Webex account. |
| [Update Room](actions/update-room.md) | update | Updates an existing room in Webex. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Webex. |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from Webex. |
| [Get Team](actions/get-team.md) | read | Retrieves a specific team from Webex. |
| [List Teams](actions/list-teams.md) | read | Lists teams in your Webex account. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in Webex. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Webex. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Webex. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a specific webhook from Webex. |
| [List Webhooks](actions/list-webhooks.md) | read | Lists webhooks in your Webex account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Webex. |

