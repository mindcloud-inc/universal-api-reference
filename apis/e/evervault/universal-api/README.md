# <img src="https://images.mindcloud.co/apps/icons/evervault_1775241472289.png" alt="Evervault logo" width="28" height="28"> Evervault: Universal API

Evervault API wrapper for encryption, relay management, webhook endpoints, and selected payments operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evervault/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://evervault.com
- **Vendor API docs:** https://docs.evervault.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Relays](actions/list-relays.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Binlookup

| Action | Operation | Description |
| --- | --- | --- |
| [BIN Lookup](actions/bin-lookup.md) | read | Retrieves BIN lookup details from Evervault. |

### Cardinsight

| Action | Operation | Description |
| --- | --- | --- |
| [Card Insights](actions/card-insights.md) | read | Retrieves payment card insights from Evervault. |

### Clienttoken

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Token](actions/create-client-token.md) | create | Creates a client token in Evervault. |

### Core

| Action | Operation | Description |
| --- | --- | --- |
| [Decrypt Data](actions/decrypt-data.md) | read | Decrypts previously encrypted data with Evervault. |
| [Encrypt Data](actions/encrypt-data.md) | create | Encrypts submitted data using Evervault encryption. |

### Function

| Action | Operation | Description |
| --- | --- | --- |
| [Run Function](actions/run-function.md) | create | Creates a function run in Evervault. |

### Merchant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Merchant](actions/create-merchant.md) | create | Creates a new merchant in Evervault. |
| [List Merchants](actions/list-merchants.md) | read | Retrieves all payment merchants from Evervault. |
| [Retrieve Merchant](actions/retrieve-merchant.md) | read | Retrieves a merchant from Evervault. |

### Relay

| Action | Operation | Description |
| --- | --- | --- |
| [Create Relay](actions/create-relay.md) | create | Creates a new relay in Evervault. |
| [Delete Relay](actions/delete-relay.md) | delete | Deletes an existing relay from Evervault. |
| [List Relays](actions/list-relays.md) | read | Retrieves all configured relays from Evervault. |
| [Retrieve Relay](actions/retrieve-relay.md) | read | Retrieves a relay from Evervault. |
| [Update Relay](actions/update-relay.md) | update | Updates an existing relay in Evervault. |

### Relaycustomdomain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Relay Custom Domain](actions/create-relay-custom-domain.md) | create | Creates a relay custom domain in Evervault. |
| [Delete Relay Custom Domain](actions/delete-relay-custom-domain.md) | delete | Deletes an existing relay custom domain from Evervault. |
| [List Relay Custom Domains](actions/list-relay-custom-domains.md) | read | Retrieves relay custom domains from Evervault. |
| [Retrieve Relay Custom Domain](actions/retrieve-relay-custom-domain.md) | read | Retrieves a relay custom domain from Evervault. |

### Tokeninspection

| Action | Operation | Description |
| --- | --- | --- |
| [Inspect Token Metadata](actions/inspect-token-metadata.md) | read | Retrieves metadata for an encrypted token from Evervault. |

### Webhookendpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a webhook endpoint in Evervault. |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete | Deletes an existing webhook endpoint from Evervault. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves all webhook endpoints from Evervault. |
| [Retrieve Webhook Endpoint](actions/retrieve-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Evervault. |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update | Updates an existing webhook endpoint in Evervault. |

