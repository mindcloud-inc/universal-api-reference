# <img src="https://images.mindcloud.co/apps/icons/steady_1773846065132.png" alt="Steady logo" width="28" height="28"> Steady: Universal API

Use Steady OAuth2 for member-scoped endpoints like /users/me and /subscriptions/me, and use the Steady API key for publication-scoped REST endpoints like /publication, /plans, and /subscriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/steady/latest
- **Category:** Marketing / Social Media
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://steadyhq.com
- **Vendor API docs:** https://developers.steadyhq.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Publication](actions/get-publication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/steady/actions/get-publication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Audio Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audio Post](actions/create-audio-post.md) | create | Creates a new audio post in Steady. |
| [Delete Audio Post](actions/delete-audio-post.md) | delete | Deletes an existing audio post from Steady. |
| [Update Audio Post](actions/update-audio-post.md) | update | Updates an existing audio post in Steady. |

### Newsletter Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Newsletter Subscribers](actions/list-newsletter-subscribers.md) | read | Retrieves newsletter subscribers for a Steady publication. |
| [Send Double Opt-In Email](actions/send-double-opt-in-email.md) | create | Sends a double opt-in email from Steady. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves membership plans for a Steady publication. |
| [List Plans for Access Control](actions/list-plans-for-access-control.md) | read | Retrieves plans for post access control in Steady. |

### Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publication](actions/get-publication.md) | read | Retrieves publication details for a Steady publication. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels a Steady subscription at the current term's end. |
| [List Active Subscriptions](actions/list-active-subscriptions.md) | read | Retrieves active subscriptions for a Steady publication. |
| [List Inactive Subscriptions](actions/list-inactive-subscriptions.md) | read | Retrieves inactive subscriptions for a Steady publication. |

