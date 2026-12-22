# <img src="https://images.mindcloud.co/apps/icons/passslot-icon_1775158668661.png" alt="Passslot logo" width="28" height="28"> Passslot: Universal API

Create, update, distribute, and manage Apple Wallet and Google Wallet passes through the Passslot REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/passslot/latest
- **Category:** Marketing
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.passslot.com
- **Vendor API docs:** https://www.passslot.com/developer/api/start

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passslot/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (38)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Actions](actions/get-template-actions.md) | read |  |
| [Update Template Actions](actions/update-template-actions.md) | update |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Pass](actions/delete-pass.md) | delete |  |
| [Get Pass Description](actions/get-pass-description.md) | read |  |
| [Get Pass Link](actions/get-pass-link.md) | read |  |
| [Get Pass Values](actions/get-pass-values.md) | read |  |
| [List Passes](actions/list-passes.md) | read |  |
| [List Passes By Pass Type](actions/list-passes-by-pass-type.md) | read |  |
| [Push Pass](actions/push-pass.md) | update |  |
| [Send Pass by Email](actions/send-pass-by-email.md) | update |  |
| [Update Pass Value](actions/update-pass-value.md) | update |  |
| [Update Pass Values](actions/update-pass-values.md) | update |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scanner](actions/create-scanner.md) | create |  |
| [Delete Scanner](actions/delete-scanner.md) | delete |  |
| [Get Scanner](actions/get-scanner.md) | read |  |
| [List Scanners](actions/list-scanners.md) | read |  |
| [Update Scanner](actions/update-scanner.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template Footer Image](actions/delete-template-footer-image.md) | delete |  |
| [Update Template Footer Image](actions/update-template-footer-image.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pass Type](actions/get-pass-type.md) | read |  |
| [List Pass Types](actions/list-pass-types.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Payment Settings](actions/get-template-payment-settings.md) | read |  |
| [Update Template Payment Settings](actions/update-template-payment-settings.md) | update |  |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Distribution Restrictions](actions/get-template-distribution-restrictions.md) | read |  |
| [Update Template Distribution Restrictions](actions/update-template-distribution-restrictions.md) | update |  |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Pass Price](actions/delete-pass-price.md) | delete |  |
| [Get Pass Price](actions/get-pass-price.md) | read |  |
| [Update Pass Price](actions/update-pass-price.md) | update |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pass Status](actions/get-pass-status.md) | read |  |
| [Update Pass Status](actions/update-pass-status.md) | update |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Delete Template](actions/delete-template.md) | delete |  |
| [Get Template](actions/get-template.md) | read |  |
| [Get Template Branding Settings](actions/get-template-branding-settings.md) | read |  |
| [Get Template Link](actions/get-template-link.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Update Template](actions/update-template.md) | update |  |
| [Update Template Branding Settings](actions/update-template-branding-settings.md) | update |  |

