# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-27-154042_1774636904299.png" alt="Communi App logo" width="28" height="28"> Communi App: Universal API

CommuniApp is a community platform for managing events, announcements, recommendations, offers, quests, polls, messaging, groups, and donations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/communiApp/latest
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://communiapp.de
- **Vendor API docs:** https://api.communiapp.de/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group": 1
  }
}'
```

## Actions (31)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article](actions/get-article.md) | read |  |
| [List Articles](actions/list-articles.md) | read |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List User Conversations](actions/list-user-conversations.md) | read |  |

### Custom Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Page](actions/get-custom-page.md) | read |  |
| [List Custom Pages](actions/list-custom-pages.md) | read |  |

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Donation](actions/get-donation.md) | read |  |
| [List Donations](actions/list-donations.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |

### Login Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login Status](actions/get-login-status.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Offer](actions/get-offer.md) | read |  |
| [List Offers](actions/list-offers.md) | read |  |

### Poll

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll](actions/get-poll.md) | read |  |
| [List Polls](actions/list-polls.md) | read |  |

### Quest

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quest](actions/get-quest.md) | read |  |
| [List Quests](actions/list-quests.md) | read |  |

### Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recommendation](actions/get-recommendation.md) | read |  |
| [List Recommendations](actions/list-recommendations.md) | read |  |

### Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [List Statistics](actions/list-statistics.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### User Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Conversation](actions/get-user-conversation.md) | read |  |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Group](actions/get-user-group.md) | read |  |
| [List User Groups](actions/list-user-groups.md) | read |  |

### User Poll Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Poll Answer](actions/get-user-poll-answer.md) | read |  |
| [List User Poll Answers](actions/list-user-poll-answers.md) | read |  |

