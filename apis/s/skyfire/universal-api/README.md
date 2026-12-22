# <img src="https://images.mindcloud.co/apps/icons/skyfire_1776961199129.png" alt="Skyfire logo" width="28" height="28"> Skyfire: Universal API

Create, verify, and charge AI identity and payment tokens

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/skyfire/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://skyfire.xyz
- **Vendor API docs:** https://docs.skyfire.xyz/docs/developer-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Services](actions/list-services.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Charge Token](actions/charge-token.md) | create | Creates a new token charge in Skyfire. |

### Enterprise User

| Action | Operation | Description |
| --- | --- | --- |
| [Create Enterprise User](actions/create-enterprise-user.md) | create | Creates a new enterprise user in Skyfire. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Agent Seller Service](actions/activate-agent-seller-service.md) | update | Activates an existing agent seller service in Skyfire. |
| [Create Agent Seller Service](actions/create-agent-seller-service.md) | create | Creates a new agent seller service in Skyfire. |
| [Deactivate Agent Seller Service](actions/deactivate-agent-seller-service.md) | update | Deactivates an existing agent seller service in Skyfire. |
| [Get Agent Seller Service](actions/get-agent-seller-service.md) | read | Retrieves an agent seller service from Skyfire. |
| [Get Agent Seller Services](actions/get-agent-seller-services.md) | read | Retrieves an agent's seller services from Skyfire. |
| [Get Service](actions/get-service.md) | read | Retrieves a service from Skyfire. |
| [Get Services by Agent](actions/get-services-by-agent.md) | read | Retrieves services for an agent in Skyfire. |
| [Get Services by Tags](actions/get-services-by-tags.md) | read | Retrieves Skyfire services by tags. |
| [List Services](actions/list-services.md) | read | Retrieves services from Skyfire. |
| [Update Agent Seller Service](actions/update-agent-seller-service.md) | update | Updates an existing agent seller service in Skyfire. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Service Tags](actions/get-all-service-tags.md) | read | Retrieves all service tags from Skyfire. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create | Creates a new token in Skyfire. |
| [Introspect Token](actions/introspect-token.md) | read | Retrieves token details from Skyfire. |

### Token Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Charges](actions/get-token-charges.md) | read | Retrieves token charges from Skyfire. |

### Wallet Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Wallet Balance](actions/get-agent-wallet-balance.md) | read | Retrieves an agent wallet balance from Skyfire. |

