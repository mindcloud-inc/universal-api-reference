# <img src="https://images.mindcloud.co/apps/icons/encodian_1777473729909.jpeg" alt="Encodian - Sign logo" width="28" height="28"> Encodian - Sign: Universal API

Send documents for signature using Encodian Sign.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/encodianSign/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.encodian.com/product/sign/
- **Vendor API docs:** https://support.encodian.com/hc/en-gb/sections/25624905449116-Power-Automate-Action-Documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Trigr Subscription Status](actions/get-trigr-subscription-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianSign/actions/get-trigr-subscription-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Sign - Send File For Signature](actions/sign-send-file-for-signature.md) | create |  |

### Trigr Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trigr Subscription Status](actions/get-trigr-subscription-status.md) | read |  |

### Trigr Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Trigr Webhook Subscription](actions/create-trigr-webhook-subscription.md) | create |  |
| [Delete Trigr Webhook Subscription](actions/delete-trigr-webhook-subscription.md) | delete |  |

