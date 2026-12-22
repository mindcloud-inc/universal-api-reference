# <img src="https://images.mindcloud.co/apps/icons/icon-logo-dark-green_1774903694979.png" alt="Loop & Tie logo" width="28" height="28"> Loop & Tie: Universal API

Loop & Tie is a corporate gifting platform API for managing teams, collections, designs, gifts, surveys, templates, packaging bundles, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loopTie/latest
- **Category:** Commerce
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loopandtie.com
- **Vendor API docs:** https://docs.loopandtie.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopTie/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Design](actions/create-design.md) | create | Creates a new design in Loop & Tie. |
| [List Designs](actions/list-designs.md) | read | Retrieves designs for a Loop & Tie team. |
| [List Logos](actions/list-logos.md) | read | Retrieves logos for a Loop & Tie team. |
| [Upload Logo](actions/upload-logo.md) | create | Creates a new logo in Loop & Tie. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Packaging Bundles](actions/list-packaging-bundles.md) | read | Retrieves packaging bundles for a Loop & Tie team. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves product collections for a Loop & Tie team. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves gift messages for a Loop & Tie team. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedulers](actions/list-schedulers.md) | read | Retrieves schedulers for a Loop & Tie team. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams available in Loop & Tie. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates for a Loop & Tie team. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Gifts](actions/bulk-create-gifts.md) | create | Creates multiple gifts at once in Loop & Tie. |
| [Cancel Gift](actions/cancel-gift.md) | delete | Cancels an unredeemed gift in Loop & Tie. |
| [Create Gift](actions/create-gift.md) | create | Creates a new gift in Loop & Tie. |
| [Get Gift](actions/get-gift.md) | read | Retrieves a gift from Loop & Tie. |
| [List Gifts](actions/list-gifts.md) | read | Retrieves gifts sent by a Loop & Tie team. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys for a Loop & Tie team. |
| [Preview Gifts](actions/preview-gifts.md) | create | Creates gift preview links in Loop & Tie. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Loop & Tie. |
| [Delete Webhook By URL](actions/delete-webhook-by-url.md) | delete | Deletes a webhook from Loop & Tie by URL. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook URLs for a Loop & Tie team. |

