# <img src="https://images.mindcloud.co/apps/icons/id-nk-xhv-gx-k-1775858238067_1775858243513.jpeg" alt="PubNub logo" width="28" height="28"> PubNub: Universal API

PubNub is a real-time messaging and event-streaming platform for building chat, live collaboration, alerts, and multi-tenant communication systems.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pubNub/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pubnub.com
- **Vendor API docs:** https://www.pubnub.com/docs/admin-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Usage Metrics](actions/get-usage-metrics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pubNub/actions/get-usage-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Create App](actions/create-app.md) | create | Creates an app in PubNub. |
| [Delete App](actions/delete-app.md) | delete | Deletes an existing app from PubNub. |
| [Get App](actions/get-app.md) | read | Retrieves an app from PubNub. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from PubNub. |
| [Update App](actions/update-app.md) | update | Updates an existing app in PubNub. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [List Applications For Customer](actions/list-applications-for-customer.md) | read | Retrieves applications for a PubNub customer. |

### Business Units

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Objects](actions/list-business-objects.md) | read | Retrieves business objects from PubNub Illuminate. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Keysets To Customer](actions/assign-keysets-to-customer.md) | update | Assigns keysets to a PubNub customer. |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in PubNub. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from PubNub. |
| [Get Customer By Keyset](actions/get-customer-by-keyset.md) | read | Retrieves a PubNub customer by keyset. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from PubNub. |
| [List Keysets For Customer](actions/list-keysets-for-customer.md) | read | Retrieves keysets for a PubNub customer. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in PubNub. |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from PubNub Illuminate. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Get Insights Data](actions/get-insights-data.md) | read | Retrieves insights data from PubNub. |
| [Get Top N Insights Data](actions/get-top-n-insights-data.md) | read | Retrieves top N insights data from PubNub. |

### Decision

| Action | Operation | Description |
| --- | --- | --- |
| [List Decisions](actions/list-decisions.md) | read | Retrieves decisions from PubNub Illuminate. |

### Keyset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Keyset](actions/create-keyset.md) | create | Creates a keyset in PubNub. |
| [Delete Keyset](actions/delete-keyset.md) | delete | Deletes an existing keyset from PubNub. |
| [Get Keyset](actions/get-keyset.md) | read | Retrieves a keyset from PubNub. |
| [List Keysets](actions/list-keysets.md) | read | Retrieves keysets from PubNub. |
| [Update Keyset](actions/update-keyset.md) | update | Updates an existing keyset in PubNub. |

### Keyset Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Keyset Configuration](actions/get-keyset-configuration.md) | read | Retrieves keyset configuration from PubNub. |
| [Update Keyset Configuration](actions/update-keyset-configuration.md) | update | Updates keyset configuration in PubNub. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics from PubNub Illuminate. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business Object](actions/create-business-object.md) | create | Creates a business object in PubNub Illuminate. |
| [Issue Customer Access Token](actions/issue-customer-access-token.md) | create | Issues a customer access token in PubNub. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [List Queries](actions/list-queries.md) | read | Retrieves queries from PubNub Illuminate. |

### Secret Key

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Rotated Secret Key](actions/delete-rotated-secret-key.md) | delete | Deletes a rotated secret key from PubNub. |
| [List Secret Keys For Keyset](actions/list-secret-keys-for-keyset.md) | read | Retrieves secret keys for a PubNub keyset. |
| [Rotate Secret Key](actions/rotate-secret-key.md) | update | Rotates a secret key for a PubNub keyset. |
| [Update Secret Key Expiration Time](actions/update-secret-key-expiration-time.md) | update | Updates secret key expiration time in PubNub. |

### Usage Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage Metrics](actions/get-usage-metrics.md) | read | Retrieves usage metrics from PubNub. |

