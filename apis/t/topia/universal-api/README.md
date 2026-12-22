# <img src="https://images.mindcloud.co/apps/icons/topia_1775150266076.png" alt="Topia logo" width="28" height="28"> Topia: Universal API

Access Topia worlds, scenes, assets, visitors, webhooks, media, and inventory through the Topia Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/topia/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://topia.io
- **Vendor API docs:** https://api.topia.io/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Worlds](actions/list-worlds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-worlds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dropped Asset](actions/get-dropped-asset.md) | read | Retrieves a dropped asset from a Topia world. |
| [Get Dropped Asset by Unique Name](actions/get-dropped-asset-by-unique-name.md) | read | Finds a dropped asset in Topia by unique name. |
| [Get Media](actions/get-media.md) | read | Retrieves media uploaded by a Topia world owner. |
| [List Avatars](actions/list-avatars.md) | read | Retrieves available avatars from Topia. |
| [List Dropped Assets](actions/list-dropped-assets.md) | read | Retrieves dropped assets from a Topia world. |
| [List Dropped Assets by Scene Drop ID](actions/list-dropped-assets-by-scene-drop-id.md) | read | Retrieves dropped assets in Topia by scene drop ID. |
| [List Expressions](actions/list-expressions.md) | read | Retrieves available expressions from the Topia catalog. |
| [List Interactive Dropped Assets](actions/list-interactive-dropped-assets.md) | read | Retrieves interactive dropped assets from a Topia world. |
| [List My Assets](actions/list-my-assets.md) | read | Retrieves assets owned by your Topia account. |
| [List Topia Assets](actions/list-topia-assets.md) | read | Retrieves Topia-provided assets from the shared library. |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Item](actions/get-inventory-item.md) | read | Retrieves an inventory item from Topia. |
| [Get Visitor Inventory Item](actions/get-visitor-inventory-item.md) | read | Retrieves a specific visitor inventory item from Topia. |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves inventory items from Topia. |
| [List Visitor Inventory Items](actions/list-visitor-inventory-items.md) | read | Retrieves a visitor's inventory items from Topia. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Enter World](actions/enter-world.md) | read |  |
| [Get Scene](actions/get-scene.md) | read | Retrieves a scene from Topia. |
| [Get World Data Object](actions/get-world-data-object.md) | read | Retrieves a world's data object from Topia. |
| [Get World Details](actions/get-world-details.md) | read | Retrieves details for a specific Topia world. |
| [List Admin Worlds](actions/list-admin-worlds.md) | read | Retrieves worlds you administer in Topia. |
| [List Interactive Worlds](actions/list-interactive-worlds.md) | read | Retrieves worlds with active interactive keys in Topia. |
| [List My Scenes](actions/list-my-scenes.md) | read | Retrieves scenes owned by your Topia account. |
| [List Topia Scenes](actions/list-topia-scenes.md) | read | Retrieves Topia-provided scenes from the shared library. |
| [List World Scenes](actions/list-world-scenes.md) | read | Retrieves scenes from a specific Topia world. |
| [List World Scenes With Dropped Assets](actions/list-world-scenes-with-dropped-assets.md) | read | Retrieves scenes and dropped assets from a Topia world. |
| [List Worlds](actions/list-worlds.md) | read | Retrieves worlds available to your Topia account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Visitor](actions/get-visitor.md) | read | Retrieves a visitor from a Topia world. |
| [Get Visitor Data Object](actions/get-visitor-data-object.md) | read | Retrieves a visitor's data object from Topia. |
| [List Visitors](actions/list-visitors.md) | read | Retrieves visitors from a Topia world. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from a Topia world. |

