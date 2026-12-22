# <img src="https://images.mindcloud.co/apps/icons/37155205_1774031034134.png" alt="Seven logo" width="28" height="28"> Seven: Universal API

Send and manage SMS, voice calls, number lookups, contacts, numbers, subaccounts, and webhooks with seven.io.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seven/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seven.io
- **Vendor API docs:** https://docs.seven.io/en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Available Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Numbers](actions/list-available-numbers.md) | read | Retrieves available numbers from Seven. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves current account balance from Seven. |

### Cnam Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get CNAM Lookup](actions/get-cnam-lookup.md) | read | Retrieves CNAM lookup details from Seven. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Seven. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Seven. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Seven. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Seven. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Seven. |

### Credit Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Transfer Credits to Subaccount](actions/transfer-credits-to-subaccount.md) | create | Creates a subaccount credit transfer in Seven. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Seven. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from Seven. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Seven. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Seven. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Seven. |

### Hlr Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get HLR Lookup](actions/get-hlr-lookup.md) | read | Retrieves HLR lookup details from Seven. |

### Mnp Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get MNP Lookup](actions/get-mnp-lookup.md) | read | Retrieves MNP lookup details from Seven. |

### Number

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Number](actions/delete-number.md) | delete | Deletes an active number from Seven. |
| [Get Active Number](actions/get-active-number.md) | read | Retrieves an active number from Seven. |
| [List Active Numbers](actions/list-active-numbers.md) | read | Retrieves active numbers from Seven. |
| [Order a Number](actions/order-a-number.md) | create | Creates a new number order in Seven. |
| [Update Number](actions/update-number.md) | update | Updates an active number in Seven. |

### Number Format

| Action | Operation | Description |
| --- | --- | --- |
| [Format Number](actions/format-number.md) | read | Retrieves formatted phone number details from Seven. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pricing](actions/get-pricing.md) | read | Retrieves pricing information from Seven. |

### Rcs Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Get RCS Capabilities](actions/get-rcs-capabilities.md) | read | Retrieves RCS capabilities from Seven. |

### Received Sms

| Action | Operation | Description |
| --- | --- | --- |
| [List Received SMS](actions/list-received-sms.md) | read | Retrieves received SMS messages from Seven. |

### Sender Id Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Sender for Voice](actions/validate-sender-for-voice.md) | create | Creates a voice sender validation in Seven. |

### Sent Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Sent Messages](actions/list-sent-messages.md) | read | Retrieves sent messages from Seven. |

### Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Delete SMS](actions/delete-sms.md) | delete | Deletes an SMS from Seven. |
| [Send SMS](actions/send-sms.md) | create | Creates a new SMS in Seven. |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statistics](actions/get-statistics.md) | read | Retrieves account statistics from Seven. |

### Subaccount

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subaccount](actions/create-subaccount.md) | create | Creates a new subaccount in Seven. |
| [Delete Subaccount](actions/delete-subaccount.md) | delete | Deletes a subaccount from Seven. |
| [List Subaccounts](actions/list-subaccounts.md) | read | Retrieves subaccounts from Seven. |
| [Update Automatic Balance Transfer](actions/update-automatic-balance-transfer.md) | update | Updates automatic balance transfer in Seven. |

### Voice Call

| Action | Operation | Description |
| --- | --- | --- |
| [End Call](actions/end-call.md) | update | Ends a voice call in Seven. |
| [Send Voice Call](actions/send-voice-call.md) | create | Creates a new voice call in Seven. |

### Voice Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Voice Messages](actions/list-voice-messages.md) | read | Retrieves voice messages from Seven. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Seven. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Seven. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Seven. |

