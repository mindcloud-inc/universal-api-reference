# <img src="https://images.mindcloud.co/apps/icons/postmark_1774898404011.png" alt="Postmark logo" width="28" height="28"> Postmark: Universal API

Send, track, and manage transactional emails

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postmark/latest
- **Category:** Communication / Email Communications
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://postmarkapp.com
- **Vendor API docs:** https://postmarkapp.com/developer/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Bounce

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bounce](actions/get-bounce.md) | read | Retrieves a bounce from Postmark. |
| [List Bounces](actions/list-bounces.md) | read | Retrieves bounces from Postmark. |
| [Reactivate Bounce](actions/reactivate-bounce.md) | update | Reactivates a bounce in Postmark. |

### Delivery Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Delivery Stats](actions/get-delivery-stats.md) | read | Retrieves delivery stats from Postmark. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a domain in Postmark. |
| [Get Domain](actions/get-domain.md) | read | Retrieves a domain from Postmark. |
| [List Domains](actions/list-domains.md) | read | Retrieves domains from Postmark. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Batch Emails](actions/send-batch-emails.md) | create | Sends batch emails through Postmark. |
| [Send Batch Template Emails](actions/send-batch-template-emails.md) | create | Sends batch template emails through Postmark. |
| [Send Email](actions/send-email.md) | create | Sends an email through Postmark. |
| [Send Template Email](actions/send-template-email.md) | create | Sends a template email through Postmark. |

### Outbound Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outbound Message Details](actions/get-outbound-message-details.md) | read | Retrieves outbound message details from Postmark. |
| [Search Outbound Messages](actions/search-outbound-messages.md) | read | Searches outbound messages in Postmark. |

### Outbound Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outbound Stats Overview](actions/get-outbound-stats-overview.md) | read | Retrieves outbound stats overview from Postmark. |

### Sender Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender Signature](actions/create-sender-signature.md) | create | Creates a sender signature in Postmark. |
| [Get Sender Signature](actions/get-sender-signature.md) | read | Retrieves a sender signature from Postmark. |
| [List Sender Signatures](actions/list-sender-signatures.md) | read | Retrieves sender signatures from Postmark. |
| [Update Sender Signature](actions/update-sender-signature.md) | update | Updates a sender signature in Postmark. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [Create Server](actions/create-server.md) | create | Creates a server in Postmark. |
| [Get Server](actions/get-server.md) | read | Retrieves a server from Postmark. |
| [Get Server Configuration](actions/get-server-configuration.md) | read | Retrieves the current Postmark server configuration. |
| [List Servers](actions/list-servers.md) | read | Retrieves servers from Postmark. |
| [Update Server](actions/update-server.md) | update | Updates a server in Postmark. |
| [Update Server Configuration](actions/update-server-configuration.md) | update | Updates the current Postmark server configuration. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in Postmark. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from Postmark. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Postmark. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Postmark. |
| [Update Template](actions/update-template.md) | update | Updates a template in Postmark. |
| [Validate Template](actions/validate-template.md) | create | Validates a template in Postmark. |

