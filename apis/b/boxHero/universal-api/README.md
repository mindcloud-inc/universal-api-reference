# <img src="https://images.mindcloud.co/apps/icons/boxhero_1774558408723.png" alt="BoxHero logo" width="28" height="28"> BoxHero: Universal API

Track inventory, manage stock, and organize items, partners, and locations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boxHero/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.boxhero.io
- **Vendor API docs:** https://rest.boxhero-app.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Linked Team](actions/get-linked-team.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-linked-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in BoxHero. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from BoxHero. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from BoxHero. |
| [List Items](actions/list-items.md) | read | Retrieves items from BoxHero. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in BoxHero. |

### Item Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Attribute](actions/create-item-attribute.md) | create | Creates a new item attribute in BoxHero. |
| [Get Item Attribute](actions/get-item-attribute.md) | read | Retrieves an item attribute from BoxHero. |
| [List Item Attributes](actions/list-item-attributes.md) | read | Retrieves item attributes from BoxHero. |
| [Update Item Attribute](actions/update-item-attribute.md) | update | Updates an existing item attribute in BoxHero. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in BoxHero. |
| [Get Location](actions/get-location.md) | read | Retrieves a location from BoxHero. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from BoxHero. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in BoxHero. |

### Location Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location Transaction](actions/create-location-transaction.md) | create |  |
| [Get Location Transaction](actions/get-location-transaction.md) | read |  |
| [List Location Transactions](actions/list-location-transactions.md) | read |  |
| [Update Location Transaction](actions/update-location-transaction.md) | update |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read | Retrieves a team member from BoxHero. |
| [List Members](actions/list-members.md) | read | Retrieves team members from BoxHero. |

### Partner

| Action | Operation | Description |
| --- | --- | --- |
| [Create Partner](actions/create-partner.md) | create | Creates a new partner in BoxHero. |
| [Get Partner](actions/get-partner.md) | read | Retrieves a partner from BoxHero. |
| [List Partners](actions/list-partners.md) | read | Retrieves partners from BoxHero. |
| [Update Partner](actions/update-partner.md) | update | Updates an existing partner in BoxHero. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Linked Team](actions/get-linked-team.md) | read | Retrieves the linked team from BoxHero. |

