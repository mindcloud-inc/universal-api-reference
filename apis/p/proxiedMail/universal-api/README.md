# <img src="https://images.mindcloud.co/apps/icons/proxied-mail_1774902055288.png" alt="ProxiedMail logo" width="28" height="28"> ProxiedMail: Universal API

Create proxy emails and receive email webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/proxiedMail/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://proxiedmail.com
- **Vendor API docs:** https://docs.proxiedmail.com/docs/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Proxy Bindings](actions/list-proxy-bindings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/list-proxy-bindings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Exchange Bearer Token For API Token](actions/exchange-bearer-token-for-api-token.md) | read |  |

### Bearer Token

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate With Username And Password](actions/authenticate-with-username-and-password.md) | create |  |

### Proxy Binding

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proxy Binding](actions/create-proxy-binding.md) | create |  |
| [List Proxy Bindings](actions/list-proxy-bindings.md) | read |  |
| [Update Proxy Binding](actions/update-proxy-binding.md) | update |  |

### Proxy Binding Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Inspect Proxy Binding Quota Usage](actions/inspect-proxy-binding-quota-usage.md) | read |  |

### Received Email Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Received Email Details](actions/get-received-email-details.md) | read |  |

### Received Email Link

| Action | Operation | Description |
| --- | --- | --- |
| [List Received Email Links](actions/list-received-email-links.md) | read |  |

### Webhook Receiver

| Action | Operation | Description |
| --- | --- | --- |
| [Create Built-In Webhook Receiver](actions/create-built-in-webhook-receiver.md) | create |  |

### Webhook Receiver Payload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Built-In Webhook Receiver Payload](actions/get-built-in-webhook-receiver-payload.md) | read |  |

