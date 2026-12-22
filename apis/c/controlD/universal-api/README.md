# <img src="https://images.mindcloud.co/apps/icons/control-d_1776175011097.png" alt="Control D logo" width="28" height="28"> Control D: Universal API

Manage DNS profiles, endpoints, filters, and analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/controlD/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://controld.com
- **Vendor API docs:** https://docs.controld.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Profiles](actions/list-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Custom Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Rule](actions/create-custom-rule.md) | create | Creates a custom rule in Control D. |
| [List Custom Rules](actions/list-custom-rules.md) | read | Retrieves custom rules for a profile from Control D. |
| [Modify Custom Rule](actions/modify-custom-rule.md) | update | Updates a custom rule in Control D. |

### Default Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Rule](actions/get-default-rule.md) | read | Retrieves the default rule from Control D. |
| [Modify Default Rule](actions/modify-default-rule.md) | update | Updates the default rule in Control D. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Endpoint](actions/create-endpoint.md) | create | Creates an endpoint in Control D. |
| [List Endpoints](actions/list-endpoints.md) | read | Retrieves endpoints from Control D. |
| [Modify Endpoint](actions/modify-endpoint.md) | update | Updates an endpoint in Control D. |

### Endpoint Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Types](actions/list-endpoint-types.md) | read | Retrieves endpoint types from Control D. |

### External Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List External Filters](actions/list-external-filters.md) | read | Retrieves external filters for a profile from Control D. |

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Modify Filters](actions/batch-modify-filters.md) | update | Updates multiple filters for a profile in Control D. |
| [List Native Filters](actions/list-native-filters.md) | read | Retrieves native filters for a profile from Control D. |
| [Modify Filter](actions/modify-filter.md) | update | Updates a filter for a profile in Control D. |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current IP](actions/get-current-ip.md) | read | Retrieves the current IP from Control D. |

### Known Ip

| Action | Operation | Description |
| --- | --- | --- |
| [Learn New IP](actions/learn-new-ip.md) | create | Creates a known IP in Control D. |
| [List Known IPs](actions/list-known-ips.md) | read | Retrieves known IPs from Control D. |

### Log Level

| Action | Operation | Description |
| --- | --- | --- |
| [List Log Levels](actions/list-log-levels.md) | read | Retrieves log levels from Control D. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves organization members from Control D. |

### Network Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Stats](actions/get-network-stats.md) | read | Retrieves network statistics from Control D. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Info](actions/get-organization-info.md) | read | Retrieves organization details from Control D. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Control D. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Products](actions/list-active-products.md) | read | Retrieves active products from Control D. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create | Creates a profile in Control D. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Control D. |
| [Modify Profile](actions/modify-profile.md) | update | Updates a profile in Control D. |

### Profile Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Profile Options](actions/list-profile-options.md) | read | Retrieves profile options from Control D. |
| [Modify Profile Option](actions/modify-profile-option.md) | update | Updates a profile option in Control D. |

### Proxy

| Action | Operation | Description |
| --- | --- | --- |
| [List Proxies](actions/list-proxies.md) | read | Retrieves proxies from Control D. |

### Rule Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rule Folder](actions/create-rule-folder.md) | create | Creates a rule folder in Control D. |
| [List Rule Folders](actions/list-rule-folders.md) | read | Retrieves rule folders for a profile from Control D. |
| [Modify Rule Folder](actions/modify-rule-folder.md) | update | Updates a rule folder in Control D. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Services In Category](actions/list-services-in-category.md) | read | Retrieves services in a category from Control D. |

### Service Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Categories](actions/list-service-categories.md) | read | Retrieves service categories from Control D. |

### Service Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Profile Services](actions/list-profile-services.md) | read | Retrieves services for a profile from Control D. |
| [Modify Profile Service](actions/modify-profile-service.md) | update | Updates a profile service in Control D. |

### Storage Region

| Action | Operation | Description |
| --- | --- | --- |
| [List Storage Regions](actions/list-storage-regions.md) | read | Retrieves storage regions from Control D. |

### Sub-organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sub-Organization](actions/create-sub-organization.md) | create | Creates a sub-organization in Control D. |
| [List Sub-Organizations](actions/list-sub-organizations.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Control D. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Data](actions/get-user-data.md) | read | Retrieves user data from Control D. |

