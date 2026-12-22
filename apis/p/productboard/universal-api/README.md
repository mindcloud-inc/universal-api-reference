# <img src="https://images.mindcloud.co/apps/icons/productboard_1773276788647.png" alt="Productboard logo" width="28" height="28"> Productboard: Universal API

Manage features, products, releases, objectives, and components

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productboard/latest
- **Category:** Productivity / Project Management
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.productboard.com
- **Vendor API docs:** https://developer.productboard.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Features](actions/list-all-features.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productboard/actions/list-all-features/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Component](actions/get-component.md) | read | Retrieves a component from your Productboard workspace. |
| [List All Components](actions/list-all-components.md) | read | Retrieves components from your Productboard workspace. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields by Type](actions/list-custom-fields-by-type.md) | read | Retrieves custom fields for a Productboard hierarchy type. |

### Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feature](actions/get-feature.md) | read | Retrieves a feature from your Productboard workspace. |
| [List All Features](actions/list-all-features.md) | read | Retrieves features from your Productboard workspace. |

### Feature Status

| Action | Operation | Description |
| --- | --- | --- |
| [List All Feature Statuses](actions/list-all-feature-statuses.md) | read | Retrieves feature statuses from your Productboard workspace. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List All Notes](actions/list-all-notes.md) | read | Retrieves notes from your Productboard workspace. |

### Objectives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Objective](actions/get-objective.md) | read | Retrieves an objective from your Productboard workspace. |
| [List All Objectives](actions/list-all-objectives.md) | read | Retrieves objectives from your Productboard workspace. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from your Productboard workspace. |
| [List All Products](actions/list-all-products.md) | read | Retrieves products from your Productboard workspace. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Release](actions/get-release.md) | read | Retrieves a release from your Productboard workspace. |
| [List All Releases](actions/list-all-releases.md) | read | Retrieves releases from your Productboard workspace. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List All Users](actions/list-all-users.md) | read | Retrieves users from your Productboard workspace. |

