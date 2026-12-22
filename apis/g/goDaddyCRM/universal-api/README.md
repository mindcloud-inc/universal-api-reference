# <img src="https://images.mindcloud.co/apps/icons/go-daddy-crm_1774541140907.png" alt="GoDaddy CRM logo" width="28" height="28"> GoDaddy CRM: Universal API

Manage GoDaddy shoppers, domains, and account data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goDaddyCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.godaddy.com
- **Vendor API docs:** https://developer.godaddy.com/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Download Certificate](actions/download-certificate.md) | read | Downloads a customer certificate from GoDaddy. |
| [List Customer Certificates](actions/list-customer-certificates.md) | read | Retrieves certificates for a GoDaddy customer. |
| [Search Certificates](actions/search-certificates.md) | read | Retrieves certificates from your GoDaddy account. |

### Dns Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add DNS Records](actions/add-dns-records.md) | update | Adds DNS records to a GoDaddy domain. |
| [Delete DNS Records By Type And Name](actions/delete-dns-records-by-type-and-name.md) | delete | Deletes DNS records from a GoDaddy domain. |
| [Get DNS Records](actions/get-dns-records.md) | read | Retrieves DNS records for a GoDaddy domain. |
| [Replace All DNS Records](actions/replace-all-dns-records.md) | update | Replaces all DNS records for a GoDaddy domain. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Check Domain Availability](actions/check-domain-availability.md) | read | Checks domain availability with the GoDaddy API. |
| [Get Domain Registration Schema](actions/get-domain-registration-schema.md) | read | Retrieves a domain registration schema from GoDaddy. |
| [Get Domain Transfer Status](actions/get-domain-transfer-status.md) | read | Retrieves domain transfer status from GoDaddy. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from your GoDaddy account. |
| [List Supported TLDs](actions/list-supported-tlds.md) | read | Retrieves supported TLDs from the GoDaddy API. |
| [Register Domain](actions/register-domain.md) | create | Registers a domain for a GoDaddy customer. |
| [Renew Domain](actions/renew-domain.md) | create | Renews a domain in your GoDaddy account. |
| [Retrieve Domain Details](actions/retrieve-domain-details.md) | read | Retrieves domain details from your GoDaddy account. |
| [Retrieve Domain Purchase Agreements](actions/retrieve-domain-purchase-agreements.md) | read | Retrieves domain purchase agreements from GoDaddy. |
| [Retry Domain Transfer In](actions/retry-domain-transfer-in.md) | create | Retries a domain transfer into GoDaddy. |
| [Start Domain Transfer In](actions/start-domain-transfer-in.md) | create | Starts a domain transfer into GoDaddy. |
| [Suggest Domains](actions/suggest-domains.md) | read | Suggests domains with the GoDaddy API. |
| [Update Domain Details](actions/update-domain-details.md) | update | Updates a domain's details in GoDaddy. |
| [Validate Domain Registration](actions/validate-domain-registration.md) | create | Validates a domain registration in GoDaddy. |
| [Validate Domain Transfer](actions/validate-domain-transfer.md) | create | Validates a domain transfer in GoDaddy. |

### Domain Action

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Actions](actions/list-domain-actions.md) | read | Retrieves actions for a GoDaddy domain. |

### Domain Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Update Domain Contacts](actions/update-domain-contacts.md) | update | Updates contacts for a GoDaddy domain. |

### Domain Privacy

| Action | Operation | Description |
| --- | --- | --- |
| [Purchase Domain Privacy](actions/purchase-domain-privacy.md) | create | Purchases domain privacy for a GoDaddy domain. |

### Nameserver

| Action | Operation | Description |
| --- | --- | --- |
| [Replace Nameservers](actions/replace-nameservers.md) | update | Replaces nameservers for a GoDaddy domain. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves customer orders from your GoDaddy account. |
| [Retrieve Order Details](actions/retrieve-order-details.md) | read | Retrieves order details from your GoDaddy account. |

### Privacy Forwarding

| Action | Operation | Description |
| --- | --- | --- |
| [Get Privacy Forwarding Settings](actions/get-privacy-forwarding-settings.md) | read | Retrieves privacy forwarding settings for a GoDaddy domain. |
| [Update Privacy Forwarding Settings](actions/update-privacy-forwarding-settings.md) | update | Updates privacy forwarding settings for a GoDaddy domain. |

### Shopper

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shopper Subaccount](actions/create-shopper-subaccount.md) | create | Creates a shopper subaccount in GoDaddy. |
| [Get Shopper Details](actions/get-shopper-details.md) | read | Retrieves shopper details from your GoDaddy account. |
| [Update Shopper Details](actions/update-shopper-details.md) | update | Updates shopper details in your GoDaddy account. |

### Shopper Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shopper Status](actions/get-shopper-status.md) | read | Retrieves shopper status from your GoDaddy account. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete | Cancels an existing subscription in GoDaddy. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from your GoDaddy account. |
| [Retrieve Subscription Details](actions/retrieve-subscription-details.md) | read | Retrieves subscription details from your GoDaddy account. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in GoDaddy. |

### Subscription Product Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Product Groups](actions/list-subscription-product-groups.md) | read | Retrieves subscription product groups from GoDaddy. |

