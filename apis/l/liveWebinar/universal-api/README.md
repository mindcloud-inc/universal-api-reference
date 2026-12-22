# <img src="https://images.mindcloud.co/apps/icons/live-webinar_1774545508871.png" alt="LiveWebinar logo" width="28" height="28"> LiveWebinar: Universal API

LiveWebinar wrapper for webinar hosting, users, webinars, registrants, participants, presenters, invites, personal rooms, and forms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/liveWebinar/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.livewebinar.com
- **Vendor API docs:** https://docs.archiebot.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Me](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveWebinar/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Personal Room](actions/create-personal-room.md) | create | Creates a personal room in LiveWebinar. |
| [Create Widget](actions/create-widget.md) | create | Creates a new widget in LiveWebinar. |
| [Create Widget Registrant](actions/create-widget-registrant.md) | create | Creates a widget registrant in LiveWebinar. |
| [Delete Widget](actions/delete-widget.md) | delete | Deletes an existing widget from LiveWebinar. |
| [Get Widget](actions/get-widget.md) | read | Retrieves a widget from LiveWebinar. |
| [Invite Widget User](actions/invite-widget-user.md) | create | Invites a user to a widget in LiveWebinar. |
| [List Widget Invites](actions/list-widget-invites.md) | read | Retrieves widget invites from LiveWebinar. |
| [List Widget Participants](actions/list-widget-participants.md) | read | Retrieves widget participants from LiveWebinar. |
| [List Widget Presenters](actions/list-widget-presenters.md) | read | Retrieves widget presenters from LiveWebinar. |
| [List Widget Registrants](actions/list-widget-registrants.md) | read | Retrieves widget registrants from LiveWebinar. |
| [List Widgets](actions/list-widgets.md) | read | Retrieves widgets from LiveWebinar. |
| [Update Widget](actions/update-widget.md) | update | Updates an existing widget in LiveWebinar. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in LiveWebinar. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from LiveWebinar. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from LiveWebinar. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in LiveWebinar. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in LiveWebinar. |
| [Disable User](actions/disable-user.md) | update | Disables a user in LiveWebinar. |
| [Enable User](actions/enable-user.md) | update | Enables a user in LiveWebinar. |
| [Get Me](actions/get-me.md) | read | Retrieves the authenticated user from LiveWebinar. |
| [Get User](actions/get-user.md) | read | Retrieves a user from LiveWebinar. |
| [List Users](actions/list-users.md) | read | Retrieves users from LiveWebinar. |
| [Search Users](actions/search-users.md) | read | Finds users in LiveWebinar. |
| [Update User](actions/update-user.md) | update | Updates an existing user in LiveWebinar. |

