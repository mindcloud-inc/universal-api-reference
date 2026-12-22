# <img src="https://images.mindcloud.co/apps/icons/group-1_1780947574384.png" alt="Anvil logo" width="28" height="28"> Anvil: Universal API

Anvil is a document automation platform for PDF templates, webforms, workflows, e-signature packets, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anvil/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.useanvil.com
- **Vendor API docs:** https://www.useanvil.com/docs/api/graphql/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Cast

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cast](actions/create-cast.md) | create | Creates a new cast in Anvil. |
| [Get Cast](actions/get-cast.md) | read | Retrieves a single cast from Anvil. |
| [Publish Cast](actions/publish-cast.md) | update | Publishes an existing cast in Anvil. |
| [Update Cast](actions/update-cast.md) | update | Updates an existing cast in Anvil. |

### Document Group

| Action | Operation | Description |
| --- | --- | --- |
| [Void Document Group](actions/void-document-group.md) | update | Voids a document group in Anvil. |

### Etch Packet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Etch Packet](actions/create-etch-packet.md) | create | Creates a new Etch packet in Anvil. |
| [Generate Etch Sign URL](actions/generate-etch-sign-url.md) | read | Generates an embedded signing URL in Anvil. |
| [Get Etch Packet](actions/get-etch-packet.md) | read | Retrieves an Etch packet from Anvil. |
| [Remove Etch Packet](actions/remove-etch-packet.md) | delete | Deletes an existing Etch packet from Anvil. |
| [Send Etch Packet](actions/send-etch-packet.md) | update | Sends or resends an Etch packet in Anvil. |
| [Update Etch Packet](actions/update-etch-packet.md) | update | Updates an existing Etch packet in Anvil. |

### Forge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Forge](actions/create-forge.md) | create | Creates a new forge in Anvil. |
| [Get Forge](actions/get-forge.md) | read | Retrieves a single forge from Anvil. |
| [Update Forge](actions/update-forge.md) | update | Updates an existing forge in Anvil. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves a single organization from Anvil. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Anvil. |

### Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Expire Signer Tokens](actions/expire-signer-tokens.md) | update | Expires a signer's active tokens in Anvil. |
| [Get Signer](actions/get-signer.md) | read | Retrieves a single signer from Anvil. |
| [Notify Signer](actions/notify-signer.md) | update | Notifies a signer by email in Anvil. |
| [Skip Signer](actions/skip-signer.md) | update | Skips an existing signer in Anvil. |
| [Update Signer](actions/update-signer.md) | update | Updates an existing signer in Anvil. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Submission](actions/create-submission.md) | create | Creates a new submission in Anvil. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a single submission from Anvil. |
| [Submit Forge](actions/submit-forge.md) | create | Submits data to a Forge webform in Anvil. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in Anvil. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Anvil. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Anvil. |
| [Remove Webhook](actions/remove-webhook.md) | delete | Deletes an existing webhook from Anvil. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Anvil. |

### Webhook Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Action](actions/create-webhook-action.md) | create | Creates a new webhook action in Anvil. |
| [Remove Webhook Action](actions/remove-webhook-action.md) | delete | Deletes an existing webhook action from Anvil. |

### Webhook Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Log](actions/get-webhook-log.md) | read | Retrieves a webhook log from Anvil. |

### Weld

| Action | Operation | Description |
| --- | --- | --- |
| [Create Weld](actions/create-weld.md) | create | Creates a new weld in Anvil. |
| [Get Weld](actions/get-weld.md) | read | Retrieves a single weld from Anvil. |
| [Publish Weld](actions/publish-weld.md) | update | Publishes an existing weld in Anvil. |
| [Update Weld](actions/update-weld.md) | update | Updates an existing weld in Anvil. |

### Weld Data

| Action | Operation | Description |
| --- | --- | --- |
| [Create Weld Data](actions/create-weld-data.md) | create | Creates new weld data in Anvil. |
| [Get Weld Data](actions/get-weld-data.md) | read | Retrieves a single weld data record from Anvil. |
| [Remove Weld Data](actions/remove-weld-data.md) | delete | Deletes existing weld data from Anvil. |
| [Update Weld Data](actions/update-weld-data.md) | update | Updates existing weld data in Anvil. |

