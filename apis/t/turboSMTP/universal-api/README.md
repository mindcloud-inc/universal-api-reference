# <img src="https://images.mindcloud.co/apps/icons/turbo-smtp_1775139667914.png" alt="turboSMTP logo" width="28" height="28"> turboSMTP: Universal API

turboSMTP is an email delivery platform with APIs for sending transactional email, suppressions, analytics, alerts, billing, email validation, and subaccount management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/turboSMTP/latest
- **Category:** Communication / Email Communications
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://serversmtp.com
- **Vendor API docs:** https://serversmtp.com/turbo-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert](actions/create-alert.md) | create | Creates a new alert in turboSMTP. |
| [Delete Alert](actions/delete-alert.md) | delete | Deletes an existing alert from turboSMTP. |
| [Get Alert](actions/get-alert.md) | read | Retrieves an alert from your turboSMTP account. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alerts from your turboSMTP account. |
| [Update Alert](actions/update-alert.md) | update | Updates an existing alert in turboSMTP. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List Consumer Keys](actions/list-consumer-keys.md) | read | Retrieves consumer keys from your turboSMTP account. |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Details](actions/get-billing-details.md) | read | Retrieves personal billing details from turboSMTP. |
| [Update Billing Details](actions/update-billing-details.md) | update | Updates personal billing details in turboSMTP. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Contact](actions/create-billing-contact.md) | create | Creates a new billing contact in turboSMTP. |
| [List Billing Contacts](actions/list-billing-contacts.md) | read | Retrieves billing contacts from your turboSMTP account. |
| [Update Billing Contact](actions/update-billing-contact.md) | update | Updates an existing billing contact in turboSMTP. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Suppressions](actions/bulk-delete-suppressions.md) | delete | Deletes suppressions in bulk from turboSMTP. |
| [Filter Suppressions](actions/filter-suppressions.md) | read | Finds suppressions in turboSMTP by custom filters. |
| [Import Suppressions](actions/import-suppressions.md) | create | Imports email suppressions into your turboSMTP account. |
| [List Suppressions](actions/list-suppressions.md) | read | Retrieves email suppressions from your turboSMTP account. |
| [List Validated Emails by List](actions/list-validated-emails-by-list.md) | read | Retrieves validated emails from a turboSMTP validation list. |
| [Send Email](actions/send-email.md) | create | Sends an email message with turboSMTP. |
| [Validate Email](actions/validate-email.md) | create | Validates an email address in turboSMTP. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Validation List Summary](actions/get-email-validation-list-summary.md) | read | Retrieves an email validation list summary from turboSMTP. |
| [List Email Validation Lists](actions/list-email-validation-lists.md) | read | Retrieves email validation lists from turboSMTP. |
| [Upload Email Validation File](actions/upload-email-validation-file.md) | create | Uploads a file for email validation in turboSMTP. |
| [Validate Email Validation List](actions/validate-email-validation-list.md) | update | Validates an email validation list in turboSMTP. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves available countries from your turboSMTP account. |
| [List States by Country](actions/list-states-by-country.md) | read | Retrieves states for a country from turboSMTP. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Item](actions/get-analytics-item.md) | read | Retrieves an analytics item from turboSMTP. |
| [List Analytics Data](actions/list-analytics-data.md) | read | Retrieves email analytics data from turboSMTP. |

### Subaccount

| Action | Operation | Description |
| --- | --- | --- |
| [Check If Account Email Exists](actions/check-if-account-email-exists.md) | read | Checks whether an account email exists in turboSMTP. |
| [List Subaccounts](actions/list-subaccounts.md) | read | Retrieves subaccounts from your turboSMTP account. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Validation Subscription](actions/get-email-validation-subscription.md) | read | Retrieves email validation subscription details from turboSMTP. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves your turboSMTP user account details. |

