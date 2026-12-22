# <img src="https://images.mindcloud.co/apps/icons/pinterest-icon_1782394195426.png" alt="Pinterest logo" width="28" height="28"> Pinterest: Universal API

Pinterest is a visual discovery and social commerce platform for creating and managing Pins, boards, media, catalogs, ads, and account analytics through the Pinterest API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinterest/latest
- **Category:** Marketing / Social Media
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pinterest.com
- **Vendor API docs:** https://developers.pinterest.com/docs/api/v5/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Boards](actions/list-boards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/list-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Ad Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Account](actions/get-ad-account.md) | read | Retrieves an ad account from Pinterest. |
| [List Ad Accounts](actions/list-ad-accounts.md) | read | Retrieves ad accounts from Pinterest. |

### Ad Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from a Pinterest ad account. |

### Ad Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Ad Groups](actions/list-ad-groups.md) | read | Retrieves ad groups from a Pinterest ad account. |

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [List Ads](actions/list-ads.md) | read | Retrieves ads from a Pinterest ad account. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Item Batch Status](actions/get-catalog-item-batch-status.md) | read | Retrieves the status of a Pinterest catalog item batch. |

### Board Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board Section](actions/create-board-section.md) | create | Creates a new board section in Pinterest. |
| [Delete Board Section](actions/delete-board-section.md) | delete | Deletes an existing board section from Pinterest. |
| [List Board Sections](actions/list-board-sections.md) | read | Retrieves board sections from a Pinterest board. |
| [Update Board Section](actions/update-board-section.md) | update | Updates an existing board section in Pinterest. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | create | Creates a new board in Pinterest. |
| [Delete Board](actions/delete-board.md) | delete | Deletes an existing board from Pinterest. |
| [Get Board](actions/get-board.md) | read | Retrieves a board from Pinterest. |
| [List Boards](actions/list-boards.md) | read | Retrieves the current user's boards from Pinterest. |
| [Search Boards](actions/search-boards.md) | read | Finds boards in Pinterest by search query. |
| [Update Board](actions/update-board.md) | update | Updates an existing board in Pinterest. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Catalog](actions/create-catalog.md) | create | Creates a new catalog in Pinterest. |
| [List Catalogs](actions/list-catalogs.md) | read | Retrieves catalogs from Pinterest. |
| [List Product Groups](actions/list-product-groups.md) | read | Retrieves product groups from a Pinterest catalog. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pin](actions/create-pin.md) | create | Creates a new pin in Pinterest. |
| [Delete Pin](actions/delete-pin.md) | delete | Deletes an existing pin from Pinterest. |
| [Get Pin](actions/get-pin.md) | read | Retrieves a pin from Pinterest. |
| [List Board Pins](actions/list-board-pins.md) | read | Retrieves pins from a Pinterest board. |
| [List Board Section Pins](actions/list-board-section-pins.md) | read | Retrieves pins from a Pinterest board section. |
| [List Pins](actions/list-pins.md) | read | Retrieves the current user's pins from Pinterest. |
| [Save Pin](actions/save-pin.md) | create | Saves a pin to a Pinterest board or section. |
| [Search Pins](actions/search-pins.md) | read | Finds pins in Pinterest by search query. |
| [Update Pin](actions/update-pin.md) | update | Updates an existing pin in Pinterest. |

### Media Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Upload](actions/get-media-upload.md) | read | Retrieves media upload details from Pinterest. |
| [Register Media Upload](actions/register-media-upload.md) | create | Registers a media upload with Pinterest. |

### Pin Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Pins Analytics](actions/get-top-pins-analytics.md) | read | Retrieves top pin analytics from Pinterest. |
| [Get Top Video Pins Analytics](actions/get-top-video-pins-analytics.md) | read | Retrieves top video pin analytics from Pinterest. |

### Pinterest Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Account Analytics](actions/get-user-account-analytics.md) | read | Retrieves analytics for the current Pinterest user account. |

### Product Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Group](actions/get-product-group.md) | read | Retrieves a product group from a Pinterest catalog. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Items](actions/get-catalog-items.md) | read | Retrieves catalog items from Pinterest. |
| [List Products By Product Group](actions/list-products-by-product-group.md) | read | Retrieves product pins from a Pinterest product group. |
| [Operate On Product Pins](actions/operate-on-product-pins.md) | update | Operates on Pinterest catalog items in batch. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Ad Account Analytics](actions/list-ad-account-analytics.md) | read | Retrieves paid ad spend and click metrics for a Pinterest ad account. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Account](actions/get-user-account.md) | read | Retrieves the current user account from Pinterest. |
| [List Followers](actions/list-followers.md) | read | Retrieves the current user's followers from Pinterest. |

