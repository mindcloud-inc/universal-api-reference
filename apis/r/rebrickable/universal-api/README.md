# <img src="https://images.mindcloud.co/apps/icons/bot1_1777488970013.png" alt="Rebrickable logo" width="28" height="28"> Rebrickable: Universal API

Access Rebrickable's LEGO catalog data for sets, parts, colors, themes, minifigs, badges, and related inventory lookups through the Rebrickable API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rebrickable/latest
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rebrickable.com/
- **Vendor API docs:** https://rebrickable.com/api/v3/docs/?key=xxxxxxxxxx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Colors](actions/list-colors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-colors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Alternate Build

| Action | Operation | Description |
| --- | --- | --- |
| [List Alternate Builds for Set](actions/list-alternate-builds-for-set.md) | read | Retrieves alternate builds for a LEGO set in Rebrickable. |

### Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Badge](actions/get-badge.md) | read | Retrieves a badge from Rebrickable by ID. |
| [List Badges](actions/list-badges.md) | read | Retrieves badges from Rebrickable user profiles. |

### Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Color](actions/get-color.md) | read | Retrieves a LEGO color from Rebrickable by ID. |
| [List Colors](actions/list-colors.md) | read | Retrieves LEGO color records from Rebrickable. |

### Element

| Action | Operation | Description |
| --- | --- | --- |
| [Get Element](actions/get-element.md) | read | Retrieves a LEGO element from Rebrickable by element ID. |

### Inventory Part

| Action | Operation | Description |
| --- | --- | --- |
| [List Minifig Parts](actions/list-minifig-parts.md) | read | Retrieves parts for a LEGO minifig in Rebrickable. |
| [List Set Parts](actions/list-set-parts.md) | read | Retrieves parts for a LEGO set in Rebrickable. |

### Minifig

| Action | Operation | Description |
| --- | --- | --- |
| [Get Minifig](actions/get-minifig.md) | read | Retrieves a LEGO minifig from Rebrickable by set number. |
| [List Minifigs](actions/list-minifigs.md) | read | Finds LEGO minifig records in Rebrickable. |
| [List Set Minifigs](actions/list-set-minifigs.md) | read | Retrieves minifigs for a LEGO set in Rebrickable. |

### Part

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part](actions/get-part.md) | read | Retrieves a LEGO part from Rebrickable by part number. |
| [List Parts](actions/list-parts.md) | read | Finds LEGO part records in Rebrickable. |

### Part Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Category](actions/get-part-category.md) | read | Retrieves a LEGO part category from Rebrickable by ID. |
| [List Part Categories](actions/list-part-categories.md) | read | Retrieves LEGO part categories from Rebrickable. |

### Part Color

| Action | Operation | Description |
| --- | --- | --- |
| [Get Part Color](actions/get-part-color.md) | read | Retrieves a LEGO part color from Rebrickable. |
| [List Part Colors](actions/list-part-colors.md) | read | Retrieves available colors for a LEGO part in Rebrickable. |

### Set

| Action | Operation | Description |
| --- | --- | --- |
| [Get Set](actions/get-set.md) | read | Retrieves a LEGO set from Rebrickable by set number. |
| [List Set Subsets](actions/list-set-subsets.md) | read | Retrieves subsets for a LEGO set in Rebrickable. |
| [List Sets](actions/list-sets.md) | read | Finds LEGO set records in Rebrickable. |
| [List Sets Containing Minifig](actions/list-sets-containing-minifig.md) | read | Retrieves sets containing a LEGO minifig in Rebrickable. |
| [List Sets Containing Part Color](actions/list-sets-containing-part-color.md) | read | Retrieves sets containing a LEGO part color in Rebrickable. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Theme](actions/get-theme.md) | read | Retrieves a LEGO theme from Rebrickable by ID. |
| [List Themes](actions/list-themes.md) | read | Retrieves LEGO theme records from Rebrickable. |

