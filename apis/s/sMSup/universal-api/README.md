# <img src="https://images.mindcloud.co/apps/icons/s-msup_1776883439272.png" alt="SMSup logo" width="28" height="28"> SMSup: Universal API

Send SMS, verify numbers, manage balances, and run 2FA flows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sMSup/latest
- **Category:** Communication / Team Messaging
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smsup.es/
- **Vendor API docs:** https://app.smsup.es/api/3.0/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read |  |

### Country Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Country Pricing](actions/get-country-pricing.md) | read |  |

### Hlr Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Request HLR Lookup](actions/request-hlr-lookup.md) | read |  |

### Pin Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request PIN](actions/request-pin.md) | create |  |

### Pin Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify PIN](actions/verify-pin.md) | read |  |

### Prefix Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prefix Pricing](actions/get-prefix-pricing.md) | read |  |

### Sms Landing

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS Landing](actions/send-sms-landing.md) | create |  |

### Sms Link

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS Link](actions/send-sms-link.md) | create |  |

### Sms Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create |  |

### Sms Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS Survey](actions/send-sms-survey.md) | create |  |

### Subaccount

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subaccount](actions/create-subaccount.md) | create |  |
| [Delete Subaccount](actions/delete-subaccount.md) | delete |  |

### Subaccount Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subaccount Balance](actions/add-subaccount-balance.md) | update |  |
| [Deduct Subaccount Balance](actions/deduct-subaccount-balance.md) | update |  |
| [Get Subaccount Balance](actions/get-subaccount-balance.md) | read |  |

### Subaccount Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subaccount Info](actions/get-subaccount-info.md) | read |  |

