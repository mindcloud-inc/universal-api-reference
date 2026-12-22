# <img src="https://images.mindcloud.co/apps/icons/adafruit-io_1774536426442.png" alt="Adafruit IO logo" width="28" height="28"> Adafruit IO: Universal API

Adafruit IO HTTP API wrapper for feeds, data, groups, webhooks, dashboards, permissions, users, tokens, actions, and blocks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/adafruitIO/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://io.adafruit.com/
- **Vendor API docs:** https://io.adafruit.com/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adafruitIO/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create | Creates an access token in Adafruit IO. |
| [Delete Token](actions/delete-token.md) | delete | Deletes an access token from Adafruit IO. |
| [Get Token](actions/get-token.md) | read | Retrieves an access token from Adafruit IO. |
| [List Tokens](actions/list-tokens.md) | read | Retrieves access tokens from Adafruit IO. |

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in Adafruit IO. |
| [Delete Action](actions/delete-action.md) | delete | Deletes an action from Adafruit IO. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from Adafruit IO. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from Adafruit IO. |
| [Replace Action](actions/replace-action.md) | update | Replaces an action in Adafruit IO. |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feed](actions/create-feed.md) | create | Creates a new feed in Adafruit IO. |
| [Create Feed in a Group](actions/create-feed-in-a-group.md) | create | Creates a feed in an Adafruit IO group. |
| [Delete Feed](actions/delete-feed.md) | delete | Deletes a feed from Adafruit IO. |
| [Get Feed](actions/get-feed.md) | read | Retrieves a feed from Adafruit IO. |
| [List Feeds](actions/list-feeds.md) | read | Retrieves feeds from Adafruit IO. |
| [List Group Feeds](actions/list-group-feeds.md) | read | Retrieves feeds from an Adafruit IO group. |
| [Update Feed](actions/update-feed.md) | update | Updates an existing feed in Adafruit IO. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Chart Feed Data](actions/chart-feed-data.md) | read | Retrieves charted data from an Adafruit IO feed. |
| [Create Data](actions/create-data.md) | create | Creates a data point in an Adafruit IO feed. |
| [Create Multiple Data Records](actions/create-multiple-data-records.md) | create | Creates multiple data points in an Adafruit IO feed. |
| [Delete Data Point](actions/delete-data-point.md) | delete | Deletes a data point from an Adafruit IO feed. |
| [Get Data Point](actions/get-data-point.md) | read | Retrieves a data point from an Adafruit IO feed. |
| [Get First Data](actions/get-first-data.md) | read | Retrieves the first data point from an Adafruit IO feed. |
| [Get Last Data](actions/get-last-data.md) | read | Retrieves the last data point from an Adafruit IO feed. |
| [Get Most Recent Data](actions/get-most-recent-data.md) | read | Retrieves the most recent feed data from Adafruit IO in CSV format. |
| [Get Next Data](actions/get-next-data.md) | read | Retrieves the next data point from an Adafruit IO feed. |
| [Get Previous Data](actions/get-previous-data.md) | read | Retrieves the previous data point from an Adafruit IO feed. |
| [List Feed Data](actions/list-feed-data.md) | read | Retrieves data points from an Adafruit IO feed. |
| [Update Data Point](actions/update-data-point.md) | update | Updates a data point in an Adafruit IO feed. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Send Arbitrary Data via Webhook](actions/send-arbitrary-data-via-webhook.md) | create | Sends raw feed data to Adafruit IO via webhook. |
| [Send Data via Webhook](actions/send-data-via-webhook.md) | create | Creates a data point in Adafruit IO via webhook. |
| [Send Notification via Webhook](actions/send-notification-via-webhook.md) | create | Sends a notification to Adafruit IO via webhook. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Feed to Group](actions/add-feed-to-group.md) | update | Adds a feed to an Adafruit IO group. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Adafruit IO. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from Adafruit IO. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Adafruit IO. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Adafruit IO. |
| [Remove Feed from Group](actions/remove-feed-from-group.md) | delete | Removes a feed from an Adafruit IO group. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Adafruit IO. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Detailed User Info](actions/get-detailed-user-info.md) | read | Retrieves detailed user throttle info from Adafruit IO. |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user info from Adafruit IO. |

