# <img src="https://images.mindcloud.co/apps/icons/favicon-developer-gyfti-fr-48x48_1777546631784.png" alt="gyfti logo" width="28" height="28"> gyfti: Universal API

Use gyfti to automate gift campaigns, store users, wallet pool updates, and webhook registrations for campaign and store events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gyfti/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gyfti.fr/
- **Vendor API docs:** https://developer.gyfti.fr/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Credentials](actions/verify-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyfti/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from gyfti. |

### Campaign Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Email Campaign](actions/add-contact-to-email-campaign.md) | create | Adds a contact to an email campaign in gyfti. |

### New Email Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Register New Email Webhook](actions/register-new-email-webhook.md) | create | Registers a new email webhook in gyfti. |

### New Order Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Register New Order Webhook](actions/register-new-order-webhook.md) | create | Registers a new order webhook in gyfti. |

### Order Update Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Register Order Update Webhook](actions/register-order-update-webhook.md) | create | Registers an order update webhook in gyfti. |

### Postal Campaign Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Postal Campaign](actions/add-contact-to-postal-campaign.md) | create | Adds a contact to a postal campaign in gyfti. |

### Store User

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Update Store User](actions/add-or-update-store-user.md) | update | Adds or updates a user in gyfti Store. |

### Store User Pool

| Action | Operation | Description |
| --- | --- | --- |
| [Add Pool to Store User](actions/add-pool-to-store-user.md) | update | Adds a pool to a gyfti Store user. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Credentials](actions/verify-credentials.md) | read | Verifies gyfti API credentials with an access token. |

