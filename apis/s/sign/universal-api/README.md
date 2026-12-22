# <img src="https://images.mindcloud.co/apps/icons/sign-icon_1782394474874.svg" alt="Sign logo" width="28" height="28"> Sign: Universal API

Build electronic-signature dossiers, invite signers, manage clients and templates, and retrieve signed documents with CM.com Sign.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cm.com/sign/
- **Vendor API docs:** https://developers.cm.com/sign/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all templates](actions/get-all-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sign/actions/get-all-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List clients](actions/list-clients.md) | read | Retrieves available clients from CM.com Sign. |
| [Update invitee](actions/update-invitee.md) | update | Updates a dossier invitee in CM.com Sign. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create dossier](actions/create-dossier.md) | create | Creates a dossier in CM.com Sign. |
| [Get dossier](actions/get-dossier.md) | read | Retrieves a dossier from CM.com Sign by ID. |
| [Seal a document](actions/seal-a-document.md) | create | Creates a sealed document in CM.com Sign. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload document](actions/upload-document.md) | create | Uploads a document to CM.com Sign. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Create invites](actions/create-invites.md) | create | Creates signing invites for a dossier in CM.com Sign. |
| [Get invite](actions/get-invite.md) | read | Retrieves a dossier invite from CM.com Sign. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create template](actions/create-template.md) | create | Creates a template in CM.com Sign. |
| [Delete template](actions/delete-template.md) | delete | Deletes a template from CM.com Sign. |
| [Get all templates](actions/get-all-templates.md) | read | Retrieves templates from CM.com Sign. |
| [Get template](actions/get-template.md) | read | Retrieves a template from CM.com Sign by ID. |
| [Update template](actions/update-template.md) | update | Updates a template in CM.com Sign. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Add webhook](actions/add-webhook.md) | create | Creates a webhook in CM.com Sign. |
| [Delete webhook](actions/delete-webhook.md) | delete | Deletes a webhook from CM.com Sign. |
| [Get webhook](actions/get-webhook.md) | read | Retrieves a webhook from CM.com Sign by ID. |
| [Update webhook](actions/update-webhook.md) | update | Updates a webhook in CM.com Sign. |

