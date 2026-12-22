# <img src="https://images.mindcloud.co/apps/icons/pledge_1774630496359.png" alt="Pledge logo" width="28" height="28"> Pledge: Universal API

Search nonprofits, create fundraisers, and process donations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pledge/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pledge.to
- **Vendor API docs:** https://developer.pledge.to/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pledge/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (18)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fundraiser](actions/create-fundraiser.md) | create | Creates a fundraiser in Pledge. |
| [Get Fundraiser](actions/get-fundraiser.md) | read | Retrieves a fundraiser from Pledge. |
| [Place Fundraiser](actions/place-fundraiser.md) | update | Updates fundraiser placement in Pledge. |
| [Update Fundraiser](actions/update-fundraiser.md) | update | Updates an existing fundraiser in Pledge. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Pledge. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Pledge. |
| [Request Organization](actions/request-organization.md) | create | Requests an organization in Pledge. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Donation](actions/create-donation.md) | create | Creates a donation in Pledge. |
| [Get Donation](actions/get-donation.md) | read | Retrieves a donation from Pledge. |
| [List Donations](actions/list-donations.md) | read | Retrieves donations from Pledge. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Impact Calculator](actions/create-impact-calculator.md) | create | Creates an impact calculator in Pledge. |
| [Get Impact Calculator](actions/get-impact-calculator.md) | read | Retrieves an impact calculator from Pledge. |
| [List Impact Calculators](actions/list-impact-calculators.md) | read | Retrieves impact calculators from Pledge. |
| [Update Impact Calculator](actions/update-impact-calculator.md) | update | Updates an impact calculator in Pledge. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a webhook endpoint in Pledge. |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete | Deletes a webhook endpoint from Pledge. |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Pledge. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from Pledge. |

