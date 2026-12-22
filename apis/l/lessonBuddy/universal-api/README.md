# <img src="https://images.mindcloud.co/apps/icons/1706354457372_1776955750452.jpeg" alt="LessonBuddy logo" width="28" height="28"> LessonBuddy: Universal API

Public API for Big Blue Swim School's LessonBuddy platform, covering documented campaign, family, inventory, and location endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lessonBuddy/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bigblueswimschool.com
- **Vendor API docs:** https://www.postman.com/bigblueswimschool/documentation/4169241-f58a8184-3099-4d87-9da8-9bd2639880a8

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Published Locations](actions/list-published-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessonBuddy/actions/list-published-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Campaign](actions/get-active-campaign.md) | read | Retrieves the active campaign for a location in LessonBuddy. |

### Inventory Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price By SKU](actions/get-price-by-sku.md) | read | Retrieves a product price in LessonBuddy by SKU. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in LessonBuddy. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Closest Locations](actions/get-closest-locations.md) | read | Finds locations in LessonBuddy by distance from coordinates. |
| [Get Location By ID](actions/get-location-by-id.md) | read | Retrieves a location from LessonBuddy by ID. |
| [Get Location By Slug](actions/get-location-by-slug.md) | read | Retrieves a location from LessonBuddy by slug. |
| [List Published Locations](actions/list-published-locations.md) | read | Retrieves published locations from LessonBuddy. |
| [Search Locations](actions/search-locations.md) | read | Finds locations in LessonBuddy near an address. |

### Location Province Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Published Locations By Province](actions/list-published-locations-by-province.md) | read | Retrieves published locations grouped by province in LessonBuddy. |

### Referral Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Referral Info](actions/get-referral-info.md) | read | Retrieves referral bonus information for a family in LessonBuddy. |

### Utm Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTM Code](actions/get-utm-code.md) | read | Finds a UTM code in LessonBuddy by tracking parameters. |

