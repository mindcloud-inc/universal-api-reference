# <img src="https://images.mindcloud.co/apps/icons/botbaba-mascot-150x150_1776093584848.png" alt="Botbaba logo" width="28" height="28"> Botbaba: Universal API

Build and manage WhatsApp and web chatbots, bot users, conversations, tags, products, and eCommerce automation data in Botbaba.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/botbaba/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://botbaba.io/
- **Vendor API docs:** https://app.botbaba.io/swagger/ui/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Bots](actions/list-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blocks](actions/get-blocks.md) | read |  |

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read |  |

### Bot Widget Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Widget Settings](actions/get-bot-widget-settings.md) | read |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Bot Conversations](actions/list-bot-conversations.md) | read |  |

### Inventory Item

| Action | Operation | Description |
| --- | --- | --- |
| [Update Product Inventory](actions/update-product-inventory.md) | update |  |
| [Update Product Inventory Total](actions/update-product-inventory-total.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Set Product Active Status](actions/set-product-active-status.md) | update |  |
| [Update Product](actions/update-product.md) | update |  |

### Product Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Category](actions/create-product-category.md) | create |  |
| [Get Product Category](actions/get-product-category.md) | read |  |
| [List Product Categories](actions/list-product-categories.md) | read |  |
| [Set Product Category Active Status](actions/set-product-category-active-status.md) | update |  |
| [Update Product Category](actions/update-product-category.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Bot Tags](actions/list-bot-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot User](actions/create-bot-user.md) | create |  |
| [Get Bot User](actions/get-bot-user.md) | read |  |

### User Field

| Action | Operation | Description |
| --- | --- | --- |
| [List User Fields](actions/list-user-fields.md) | read |  |

