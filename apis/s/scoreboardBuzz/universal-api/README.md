# <img src="https://images.mindcloud.co/apps/icons/scoreboard-buzz_1774990453108.png" alt="Scoreboard Buzz logo" width="28" height="28"> Scoreboard Buzz: Universal API

Track activities, manage games, and score team performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scoreboardBuzz/latest
- **Category:** Productivity / Project Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.scoreboardbuzz.com/
- **Vendor API docs:** https://docs.scoreboardbuzz.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Activities](actions/list-recent-activities.md) | read | Retrieves recent activities from Scoreboard Buzz. |
| [Score Activities](actions/score-activities.md) | create | Creates scored activities in Scoreboard Buzz in one request. |

### Game

| Action | Operation | Description |
| --- | --- | --- |
| [Get Game Payload](actions/get-game-payload.md) | read | Retrieves a game payload from Scoreboard Buzz. |
| [List Games](actions/list-games.md) | read | Retrieves games from Scoreboard Buzz. |
| [List Recent Game Ended Events](actions/list-recent-game-ended-events.md) | read | Retrieves recent game-ended events from Scoreboard Buzz. |

### Trackable

| Action | Operation | Description |
| --- | --- | --- |
| [List Trackables](actions/list-trackables.md) | read | Retrieves trackables from Scoreboard Buzz. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Scoreboard Buzz. |
| [Register User With Knock](actions/register-user-with-knock.md) | create | Creates a Knock registration for the authenticated user in Scoreboard Buzz. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in Scoreboard Buzz. |
| [Remove Webhook Subscription](actions/remove-webhook-subscription.md) | delete | Deletes a webhook subscription from Scoreboard Buzz. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from Scoreboard Buzz. |

