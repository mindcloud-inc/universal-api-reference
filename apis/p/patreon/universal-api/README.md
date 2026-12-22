# <img src="https://images.mindcloud.co/apps/icons/patreon_1773266825199.png" alt="Patreon logo" width="28" height="28"> Patreon: Universal API

Manage Patreon campaigns, members, posts, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/patreon/latest
- **Category:** Marketing / Social Media
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.patreon.com
- **Vendor API docs:** https://docs.patreon.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Identity](actions/get-identity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/patreon/actions/get-identity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Announcements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post](actions/get-post.md) | read | Retrieves a post by ID from Patreon. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts for a Patreon campaign. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign by ID from Patreon. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns owned by the authorized user from Patreon. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a member by ID from Patreon. |
| [List Members](actions/list-members.md) | read | Retrieves members for a Patreon campaign. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Identity](actions/get-identity.md) | read | Retrieves the authenticated user's profile from Patreon. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook for the current Patreon campaign. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Patreon. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks created by your client from Patreon. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Patreon. |

