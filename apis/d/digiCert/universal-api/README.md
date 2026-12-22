# <img src="https://images.mindcloud.co/apps/icons/digi-cert_1775824975599.png" alt="DigiCert logo" width="28" height="28"> DigiCert: Universal API

DigiCert lets you manage CertCentral accounts, domains, organizations, certificate orders, users, products, webhooks, finance, and related Services API resources from one integration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digiCert/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digicert.com/
- **Vendor API docs:** https://dev.digicert.com/certcentral-apis/services-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiCert/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves your CertCentral account details from DigiCert. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Details](actions/get-api-key-details.md) | read | Retrieves details for an API key in DigiCert. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from your DigiCert account. |

### Auth Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Key Details](actions/get-auth-key-details.md) | read | Retrieves details for an AuthKey in DigiCert. |
| [List Auth Keys](actions/list-auth-keys.md) | read | Retrieves active AuthKeys linked to your DigiCert account. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [View Balance](actions/view-balance.md) | read | Retrieves your current DigiCert account balance. |

### Container

| Action | Operation | Description |
| --- | --- | --- |
| [Get Container Details](actions/get-container-details.md) | read | Retrieves details for a container in DigiCert. |
| [List Containers](actions/list-containers.md) | read | Retrieves containers from your DigiCert account. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract Details](actions/get-contract-details.md) | read | Retrieves active contract details from your DigiCert account. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Details](actions/get-domain-details.md) | read | Retrieves details for a domain in DigiCert. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from your DigiCert account. |

### Domain Dcv Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain DCV Methods](actions/list-domain-dcv-methods.md) | read | Retrieves available domain DCV methods from DigiCert. |

### Domain Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Validation Details](actions/get-domain-validation-details.md) | read | Retrieves validation details for a domain in DigiCert. |

### Domain Validation Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Validation Types](actions/get-domain-validation-types.md) | read | Retrieves available domain validation types from DigiCert. |

### Duplicate

| Action | Operation | Description |
| --- | --- | --- |
| [List Duplicates](actions/list-duplicates.md) | read | Retrieves duplicate certificates for a DigiCert order. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Details](actions/get-order-details.md) | read | Retrieves details for a certificate order in DigiCert. |
| [List Orders](actions/list-orders.md) | read | Retrieves certificate orders from your DigiCert account. |

### Order Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Notes](actions/list-order-notes.md) | read | Retrieves notes for a DigiCert certificate order. |

### Order Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Validation Status](actions/get-order-validation-status.md) | read | Retrieves validation status for a DigiCert order. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves details for an organization in DigiCert. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your DigiCert account. |

### Organization Approver

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Approvers](actions/list-organization-approvers.md) | read | Retrieves potential organization approvers from DigiCert. |

### Organization Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Validation Details](actions/get-organization-validation-details.md) | read | Retrieves validation details for an organization in DigiCert. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Check Permission](actions/check-permission.md) | read | Checks whether the authenticated user has a DigiCert permission. |
| [List Permissions](actions/list-permissions.md) | read | Retrieves permissions for the authenticated DigiCert user. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [List Pricing](actions/list-pricing.md) | read | Retrieves product pricing from your DigiCert account. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Details](actions/get-product-details.md) | read | Retrieves details for a DigiCert product. |
| [List Products](actions/list-products.md) | read | Retrieves products available to your DigiCert account. |

### Reissue

| Action | Operation | Description |
| --- | --- | --- |
| [List Reissues](actions/list-reissues.md) | read | Retrieves certificate reissues for a DigiCert order. |

### Service User

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Users](actions/list-service-users.md) | read | Retrieves service users from your DigiCert account. |

### Subaccount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subaccount Details](actions/get-subaccount-details.md) | read | Retrieves details for a DigiCert subaccount. |
| [List Subaccounts](actions/list-subaccounts.md) | read | Retrieves subaccounts from your DigiCert account. |

### Subaccount Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Subaccount Domains](actions/list-subaccount-domains.md) | read | Retrieves domain details from a DigiCert subaccount. |

### Subaccount Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Subaccount Orders](actions/list-subaccount-orders.md) | read | Retrieves orders from a DigiCert subaccount and its children. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves details for a user in DigiCert. |
| [List Users](actions/list-users.md) | read | Retrieves users from your DigiCert account. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your DigiCert account. |

### Webhook Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Event Logs](actions/get-webhook-event-logs.md) | read | Retrieves event logs for a DigiCert webhook. |

