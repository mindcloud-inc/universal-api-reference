# <img src="https://images.mindcloud.co/apps/icons/idx2lt-dm-qz-1776704598783_1776704604253.png" alt="Fidel API logo" width="28" height="28"> Fidel API: Universal API

Link payment cards and monitor card transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fidelAPI/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fidelapi.com
- **Vendor API docs:** https://docs.fidelapi.com/docs/select

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Brands](actions/list-brands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fidelAPI/actions/list-brands/run" \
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

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Brand](actions/create-brand.md) | create | Creates a new brand in Fidel API. |
| [Get Brand](actions/get-brand.md) | read | Retrieves a brand from Fidel API. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Fidel API. |
| [Update Brand](actions/update-brand.md) | update | Updates an existing brand in Fidel API. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a card in a Fidel program. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from Fidel API. |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from a Fidel program. |
| [Update Card Metadata](actions/update-card-metadata.md) | update | Updates metadata for a Fidel card. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a location in a Fidel program. |
| [Get Location](actions/get-location.md) | read | Retrieves a location from Fidel API. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from a Fidel program. |
| [List Locations by Brand](actions/list-locations-by-brand.md) | read | Retrieves locations for a brand in Fidel API. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Fidel API. |

### Mid

| Action | Operation | Description |
| --- | --- | --- |
| [List MIDs](actions/list-mids.md) | read | Retrieves MIDs from a Fidel program. |

### Mid Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create MID Request](actions/create-mid-request.md) | create | Creates a MID request in Fidel API. |

### Missing Transaction Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Missing Transaction Request](actions/create-missing-transaction-request.md) | create | Creates a missing transaction request in Fidel API. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Offer on Card](actions/activate-offer-on-card.md) | create | Activates an offer on a Fidel card. |
| [Create Offer](actions/create-offer.md) | create | Creates a new offer in Fidel API. |
| [Get Offer](actions/get-offer.md) | read | Retrieves an offer from Fidel API. |
| [Link Location to Offer](actions/link-location-to-offer.md) | create | Links a location to an offer in Fidel API. |
| [List Offers](actions/list-offers.md) | read | Retrieves offers from Fidel API. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook (Program)](actions/create-webhook-program.md) | create | Creates a webhook for a Fidel program. |
| [Delete Offer](actions/delete-offer.md) | delete | Deletes an existing offer from Fidel API. |
| [Get MID](actions/get-mid.md) | read | Retrieves a MID from a Fidel program. |
| [Get MID Request](actions/get-mid-request.md) | read | Retrieves a MID request from Fidel API. |
| [Get Missing Transaction Request](actions/get-missing-transaction-request.md) | read | Retrieves a missing transaction request from Fidel API. |
| [List MID Requests](actions/list-mid-requests.md) | read | Retrieves MID requests from a Fidel program. |
| [List Missing Transaction Requests](actions/list-missing-transaction-requests.md) | read | Retrieves missing transaction requests from a Fidel program. |
| [Update Offer](actions/update-offer.md) | update | Updates an existing offer in Fidel API. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Fidel API. |

### Program

| Action | Operation | Description |
| --- | --- | --- |
| [Create Program](actions/create-program.md) | create | Creates a new program in Fidel API. |
| [Get Program](actions/get-program.md) | read | Retrieves a program from Fidel API. |
| [List Programs](actions/list-programs.md) | read | Retrieves programs from Fidel API. |
| [Sync Program](actions/sync-program.md) | update | Syncs an existing program in Fidel API. |
| [Update Program](actions/update-program.md) | update | Updates an existing program in Fidel API. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Fidel API. |
| [List Transactions by Card](actions/list-transactions-by-card.md) | read | Retrieves transactions for a Fidel card. |
| [List Transactions by Program](actions/list-transactions-by-program.md) | read | Retrieves transactions for a Fidel program. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Fidel API. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from a Fidel program. |

