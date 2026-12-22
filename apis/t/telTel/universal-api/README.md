# <img src="https://images.mindcloud.co/apps/icons/tel-tel_1776099613449.png" alt="TelTel logo" width="28" height="28"> TelTel: Universal API

TelTel provides REST APIs for managing telecom account data including users, devices, calls, SMS, contacts, phone numbers, number lookup, and autodialer resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/telTel/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teltel.io
- **Vendor API docs:** https://doc.teltel.io/en/integration-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/telTel/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List SMS Campaign Actions](actions/list-sms-campaign-actions.md) | read | Retrieves SMS campaign action history from TelTel. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a click-to-call request in TelTel. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from your TelTel account. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Campaign](actions/create-sms-campaign.md) | create | Creates a new SMS campaign in TelTel. |
| [Get Autodialer](actions/get-autodialer.md) | read | Retrieves an autodialer campaign from TelTel. |
| [Get SMS Campaign](actions/get-sms-campaign.md) | read | Retrieves an SMS campaign from TelTel. |
| [List Autodialers](actions/list-autodialers.md) | read | Retrieves autodialer campaigns from your TelTel account. |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read | Retrieves SMS campaigns from your TelTel account. |
| [Run SMS Campaign Action](actions/run-sms-campaign-action.md) | update | Performs an action on an SMS campaign in TelTel. |
| [Update SMS Campaign](actions/update-sms-campaign.md) | update | Updates an existing SMS campaign in TelTel. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in TelTel. |
| [Create Contacts](actions/create-contacts.md) | create | Creates multiple new contacts in TelTel. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a single contact from TelTel. |
| [List Contact Group Contacts](actions/list-contact-group-contacts.md) | read | Retrieves contacts from a TelTel contact group. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your TelTel account. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in TelTel. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Devices](actions/get-devices.md) | read | Retrieves devices from your TelTel account. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Group](actions/create-contact-group.md) | create | Creates a new contact group in TelTel. |
| [Get Contact Group](actions/get-contact-group.md) | read | Retrieves a contact group from TelTel. |
| [List Contact Groups](actions/list-contact-groups.md) | read | Retrieves contact groups from your TelTel account. |
| [Update Contact Group](actions/update-contact-group.md) | update | Updates an existing contact group in TelTel. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbound SMS Report](actions/get-inbound-sms-report.md) | read | Retrieves an inbound SMS report from TelTel. |
| [Get SMS Report](actions/get-sms-report.md) | read | Retrieves an outbound SMS report from TelTel. |
| [List Inbound SMS Reports](actions/list-inbound-sms-reports.md) | read | Retrieves inbound SMS reports from your TelTel account. |
| [List SMS Reports](actions/list-sms-reports.md) | read | Retrieves outbound SMS reports from your TelTel account. |
| [Send Bulk SMS](actions/send-bulk-sms.md) | create | Sends multiple SMS messages in a single TelTel request. |
| [Send SMS](actions/send-sms.md) | create | Sends a single SMS message in TelTel. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Number Orders](actions/list-number-orders.md) | read | Retrieves phone number orders from your TelTel account. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Phone Number To Groups](actions/assign-phone-number-to-groups.md) | update | Assigns a phone number to groups in TelTel. |
| [Assign Phone Number To Users](actions/assign-phone-number-to-users.md) | update | Assigns a phone number to users in TelTel. |
| [Get Available Number Country](actions/get-available-number-country.md) | read | Retrieves available number country details from TelTel. |
| [Get Phone Number](actions/get-phone-number.md) | read | Retrieves a phone number from TelTel. |
| [List Available Number Countries](actions/list-available-number-countries.md) | read | Retrieves available phone number countries from TelTel. |
| [List Available Number Price Groups](actions/list-available-number-price-groups.md) | read | Retrieves available phone number price groups from TelTel. |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from your TelTel account. |
| [Lookup Phone Numbers](actions/lookup-phone-numbers.md) | read | Looks up phone numbers in TelTel. |
| [Update Phone Number](actions/update-phone-number.md) | update | Updates an existing phone number in TelTel. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Statuses](actions/get-user-statuses.md) | read | Retrieves user statuses from your TelTel account. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves account balance details from your TelTel account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read | Retrieves users from your TelTel account. |

