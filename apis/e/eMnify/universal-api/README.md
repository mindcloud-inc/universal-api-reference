# <img src="https://images.mindcloud.co/apps/icons/e-mnify_1774022542888.png" alt="EMnify logo" width="28" height="28"> EMnify: Universal API

Manage IoT connectivity, SIMs, endpoints, and service profiles

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eMnify/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.emnify.com
- **Vendor API docs:** https://docs.emnify.com/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Endpoint Details](actions/get-endpoint-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "Paste the auth_token from Retrieve Authentication Token",
    "endpointId": "18811970"
  }
}'
```

## Actions (28)

### Application Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Application Token](actions/create-application-token.md) | create | Creates a new application token in EMnify. |
| [List Application Tokens](actions/list-application-tokens.md) | read | Retrieves a list of application tokens from EMnify. |
| [Update Application Token](actions/update-application-token.md) | update | Updates an existing application token in EMnify. |

### Authentication Token

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Authentication Token](actions/retrieve-authentication-token.md) | create | Retrieves an authentication token from EMnify. |

### Data Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Endpoint Data Quota Details](actions/retrieve-endpoint-data-quota-details.md) | read | Retrieves endpoint data quota details from EMnify. |
| [Set Endpoint Data Quota](actions/set-endpoint-data-quota.md) | create | Sets a new data quota for an endpoint in EMnify. |

### Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Endpoint](actions/create-endpoint.md) | create | Creates a new endpoint in EMnify. |
| [Delete Endpoint](actions/delete-endpoint.md) | delete | Deletes an endpoint and its child entities from EMnify. |
| [Get Endpoint Details](actions/get-endpoint-details.md) | read | Retrieves details for an endpoint from EMnify. |
| [List Endpoints](actions/list-endpoints.md) | read | Retrieves a list of endpoints from EMnify. |
| [Update Endpoint](actions/update-endpoint.md) | update | Updates an existing endpoint in EMnify. |

### Endpoint Connectivity Information

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Endpoint Connectivity Information](actions/retrieve-endpoint-connectivity-information.md) | read | Retrieves connectivity information for an endpoint from EMnify. |

### Endpoint Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Events](actions/list-endpoint-events.md) | read | Retrieves events for an endpoint from EMnify. |

### Endpoint Sms

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint SMS Messages](actions/list-endpoint-sms-messages.md) | read | Retrieves SMS messages for an endpoint from EMnify. |

### Endpoint Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Endpoint Usage And Cost Statistics](actions/get-endpoint-usage-and-cost-statistics.md) | read | Retrieves endpoint usage and cost statistics from EMnify. |

### Endpoint Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Statuses](actions/list-endpoint-statuses.md) | read | Retrieves available endpoint statuses from EMnify. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from EMnify. |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read | Retrieves available event types from EMnify. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Organization Details](actions/get-my-organization-details.md) | read | Retrieves your organization details from EMnify. |

### Organization Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Organization Traffic And Cost Statistics](actions/get-monthly-organization-traffic-and-cost-statistics.md) | read | Retrieves monthly organization traffic and cost statistics from EMnify. |

### Service Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Profile](actions/create-service-profile.md) | create | Creates a new service profile in EMnify. |
| [List Service Profiles](actions/list-service-profiles.md) | read | Retrieves a list of service profiles from EMnify. |
| [Retrieve Service Profile](actions/retrieve-service-profile.md) | read | Retrieves a service profile from EMnify. |
| [Update Service Profile](actions/update-service-profile.md) | update | Updates an existing service profile in EMnify. |

### Sim

| Action | Operation | Description |
| --- | --- | --- |
| [List SIMs](actions/list-sims.md) | read | Retrieves a list of SIMs from EMnify. |

### Sim Status

| Action | Operation | Description |
| --- | --- | --- |
| [List SIM Statuses](actions/list-sim-statuses.md) | read | Retrieves available SIM statuses from EMnify. |

### Tariff Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tariff Profile Details](actions/get-tariff-profile-details.md) | read | Retrieves tariff profile details from EMnify. |
| [List Tariff Profiles](actions/list-tariff-profiles.md) | read | Retrieves a list of tariff profiles from EMnify. |

