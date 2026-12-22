# <img src="https://images.mindcloud.co/apps/icons/sendbird-icon-512_1776185965578.png" alt="Sendbird logo" width="28" height="28"> Sendbird: Universal API

Sendbird Chat Platform API for managing users, channels, messages, moderation, application settings, webhooks, reports, bots, exports, and analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendbird/latest
- **Category:** Communication / Team Messaging
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendbird.com
- **Vendor API docs:** https://docs.sendbird.com/docs/chat/platform-api/v3/prepare-to-use-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Announcement](actions/get-announcement.md) | read |  |
| [List Announcements](actions/list-announcements.md) | read |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Group Channel Invitation](actions/accept-group-channel-invitation.md) | update |  |
| [Create Group Channel](actions/create-group-channel.md) | create |  |
| [Create Group Channel Metacounters](actions/create-group-channel-metacounters.md) | create |  |
| [Create Group Channel Metadata](actions/create-group-channel-metadata.md) | create |  |
| [Create Open Channel](actions/create-open-channel.md) | create |  |
| [Decline Group Channel Invitation](actions/decline-group-channel-invitation.md) | update |  |
| [Delete Group Channel](actions/delete-group-channel.md) | delete |  |
| [Delete Group Channel Metacounters](actions/delete-group-channel-metacounters.md) | delete |  |
| [Delete Group Channel Metadata](actions/delete-group-channel-metadata.md) | delete |  |
| [Delete Open Channel](actions/delete-open-channel.md) | delete |  |
| [Get Group Channel](actions/get-group-channel.md) | read |  |
| [Get Open Channel](actions/get-open-channel.md) | read |  |
| [Hide Group Channel](actions/hide-group-channel.md) | update |  |
| [Invite Group Channel Members](actions/invite-group-channel-members.md) | create |  |
| [Join Group Channel](actions/join-group-channel.md) | update |  |
| [Leave Group Channel](actions/leave-group-channel.md) | update |  |
| [List Group Channels](actions/list-group-channels.md) | read |  |
| [List Group Channels By User](actions/list-group-channels-by-user.md) | read |  |
| [List Open Channels](actions/list-open-channels.md) | read |  |
| [Reset Group Channel User History](actions/reset-group-channel-user-history.md) | update |  |
| [Unhide Group Channel](actions/unhide-group-channel.md) | delete |  |
| [Update Group Channel](actions/update-group-channel.md) | update |  |
| [Update Group Channel Metacounters](actions/update-group-channel-metacounters.md) | update |  |
| [Update Group Channel Metadata](actions/update-group-channel-metadata.md) | update |  |
| [Update Open Channel](actions/update-open-channel.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Channel Custom Type](actions/create-group-channel-custom-type.md) | create |  |
| [Delete Group Channel Custom Type](actions/delete-group-channel-custom-type.md) | delete |  |
| [Get Bot](actions/get-bot.md) | read |  |
| [Get Channel Invitation Preference](actions/get-channel-invitation-preference.md) | read |  |
| [Get Group Channel Custom Type](actions/get-group-channel-custom-type.md) | read |  |
| [Get Poll](actions/get-poll.md) | read |  |
| [List Bots](actions/list-bots.md) | read |  |
| [List Data Exports](actions/list-data-exports.md) | read |  |
| [List Group Channel Custom Types](actions/list-group-channel-custom-types.md) | read |  |
| [List Polls](actions/list-polls.md) | read |  |
| [Update Channel Invitation Preference](actions/update-channel-invitation-preference.md) | update |  |
| [Update Group Channel Custom Type](actions/update-group-channel-custom-type.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Check Group Channel Member](actions/check-group-channel-member.md) | read |  |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Get User](actions/get-user.md) | read |  |
| [List Group Channel Members](actions/list-group-channel-members.md) | read |  |
| [List Open Channel Participants](actions/list-open-channel-participants.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

