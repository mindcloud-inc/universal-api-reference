# <img src="https://images.mindcloud.co/apps/icons/24438-themeforest-logo-envato-icon-vector-icon-vector-eps_1777392283943.png" alt="Themeforest logo" width="28" height="28"> Themeforest: Universal API

Search ThemeForest marketplace items, inspect Envato catalog details, and access connected Envato Market account, purchase, and author-sale data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/themeForest/latest
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://themeforest.net
- **Vendor API docs:** https://build.envato.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Email](actions/get-account-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-account-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Catalog Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Collection](actions/get-catalog-collection.md) | read | Retrieves details for an Envato catalog collection. |

### Catalog Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Item](actions/get-catalog-item.md) | read | Retrieves details for an Envato catalog item. |

### Catalog Item Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Item Version](actions/get-catalog-item-version.md) | read | Retrieves the latest version for an Envato catalog item. |

### Envato Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves details for the connected Envato account. |

### Envato Account Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Email](actions/get-account-email.md) | read | Retrieves the connected Envato account email. |

### Envato Author Sale

| Action | Operation | Description |
| --- | --- | --- |
| [List Author Sales](actions/list-author-sales.md) | read | Retrieves author sales from Envato Market. |

### Envato Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchases](actions/list-purchases.md) | read | Retrieves Envato purchases for the connected account. |

### Envato User Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Badges](actions/get-user-badges.md) | read | Retrieves badges for an Envato user. |

### Envato User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves profile details for an Envato user. |

### Envato Username

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Username](actions/get-account-username.md) | read | Retrieves the connected Envato account username. |

### Featured Themeforest Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest Featured Items](actions/get-themeforest-featured-items.md) | read | Retrieves featured marketplace items from ThemeForest. |

### Item Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Item Comments](actions/search-item-comments.md) | read | Finds comments for an Envato item by search term. |

### Item Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Prices](actions/get-item-prices.md) | read | Retrieves license prices for an Envato item. |

### New Themeforest File

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest New Files](actions/get-themeforest-new-files.md) | read | Retrieves new marketplace files for a ThemeForest category. |

### Popular Themeforest Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest Popular Items](actions/get-themeforest-popular-items.md) | read | Retrieves popular marketplace items from ThemeForest. |

### Random New Themeforest File

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest Random New Files](actions/get-themeforest-random-new-files.md) | read | Retrieves random new marketplace files from ThemeForest. |

### Similar Item

| Action | Operation | Description |
| --- | --- | --- |
| [Find Similar Items](actions/find-similar-items.md) | read | Finds items similar to an Envato item. |

### Themeforest Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest Categories](actions/get-themeforest-categories.md) | read | Retrieves marketplace category listings from ThemeForest. |

### Themeforest File Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get ThemeForest File Counts](actions/get-themeforest-file-counts.md) | read | Retrieves marketplace file counts from ThemeForest. |

### Themeforest Item

| Action | Operation | Description |
| --- | --- | --- |
| [Search ThemeForest Items](actions/search-themeforest-items.md) | read | Finds ThemeForest items by search term. |

### User Item By Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Items By Site](actions/get-user-items-by-site.md) | read | Retrieves an Envato user's item counts by site. |

### User New File

| Action | Operation | Description |
| --- | --- | --- |
| [Get New Files From User](actions/get-new-files-from-user.md) | read | Retrieves new marketplace files from an Envato user. |

