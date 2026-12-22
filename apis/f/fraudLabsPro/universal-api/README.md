# <img src="https://images.mindcloud.co/apps/icons/fraud-labs-pro_1775670083630.png" alt="FraudLabs Pro logo" width="28" height="28"> FraudLabs Pro: Universal API

Screen orders, users, SMS verification requests, and payment outcomes with FraudLabs Pro’s fraud-detection API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fraudLabsPro/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fraudlabspro.com/
- **Vendor API docs:** https://www.fraudlabspro.com/developer/api/screen-order

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Order Result](actions/get-order-result.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraudLabsPro/actions/get-order-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (9)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification Result](actions/get-verification-result.md) | read | Retrieves an SMS verification result from FraudLabs Pro. |
| [Send SMS Verification](actions/send-sms-verification.md) | create | Sends an SMS verification in FraudLabs Pro. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback Order](actions/feedback-order.md) | update | Updates order feedback in FraudLabs Pro. |
| [Get Order Result](actions/get-order-result.md) | read | Retrieves an order result from FraudLabs Pro. |
| [Screen Order](actions/screen-order.md) | create | Screens an order for fraud in FraudLabs Pro. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback Payment](actions/feedback-payment.md) | update | Updates payment feedback in FraudLabs Pro. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Feedback User](actions/feedback-user.md) | update | Updates user feedback in FraudLabs Pro. |
| [Get User Result](actions/get-user-result.md) | read | Retrieves a user result from FraudLabs Pro. |
| [Screen User](actions/screen-user.md) | create | Screens a user for fraud in FraudLabs Pro. |

