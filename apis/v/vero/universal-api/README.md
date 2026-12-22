# <img src="https://images.mindcloud.co/apps/icons/2190469_1774377149706.png" alt="Vero logo" width="28" height="28"> Vero: Universal API

Vero is a customer messaging and event tracking platform for lifecycle messaging and product data ingestion.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vero/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getvero.com/
- **Vendor API docs:** https://help.getvero.com/api-reference/track/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Trigger](actions/get-trigger.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vero/actions/get-trigger/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "trigger_example"
  }
}'
```

## Actions (18)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Campaign](actions/cancel-campaign.md) | delete | Cancels an existing campaign in Vero. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Vero. |
| [Launch Campaign](actions/launch-campaign.md) | update | Launches an existing campaign in Vero. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves all campaign records from Vero. |
| [Retrieve Campaign](actions/retrieve-campaign.md) | read | Retrieves a campaign record from Vero. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Vero. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create | Tracks an event record in Vero. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves all message records from Vero. |
| [Retrieve Message](actions/retrieve-message.md) | read | Retrieves a message record from Vero. |
| [Update Message](actions/update-message.md) | update | Updates an existing message in Vero. |

### Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trigger](actions/get-trigger.md) | read | Retrieves a trigger record from Vero. |
| [Update Trigger](actions/update-trigger.md) | update | Updates an existing trigger in Vero. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Alias](actions/alias.md) | update | Aliases an existing user record in Vero. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Vero. |
| [Edit Tags](actions/edit-tags.md) | update | Updates a user's tags in Vero. |
| [Identify](actions/identify.md) | create | Identifies a user profile in Vero. |
| [Resubscribe](actions/resubscribe.md) | update | Resubscribes a user in Vero globally. |
| [Unsubscribe](actions/unsubscribe.md) | update | Unsubscribes a user in Vero globally. |

