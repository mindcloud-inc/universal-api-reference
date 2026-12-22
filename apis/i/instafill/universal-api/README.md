# <img src="https://images.mindcloud.co/apps/icons/instafill_1775823352551.png" alt="Instafill logo" width="28" height="28"> Instafill: Universal API

Upload forms, manage reusable profiles, create filling sessions, and run PDF utility workflows with Instafill.ai.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instafill/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://instafill.ai
- **Vendor API docs:** https://docs.instafill.ai/docs/api/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instafill/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read |  |

### Conversion Job

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Form](actions/convert-form.md) | create |  |
| [Get Conversion Status](actions/get-conversion-status.md) | read |  |

### Flat Check

| Action | Operation | Description |
| --- | --- | --- |
| [Check Flat PDF](actions/check-flat.md) | create |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Search Forms](actions/search-forms.md) | read |  |
| [Upload Form](actions/upload-form.md) | create |  |

### Make Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Make Hook](actions/delete-make-hook.md) | delete |  |
| [Subscribe Make Hook](actions/subscribe-make-hook.md) | create |  |

### N8n Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete n8n Hook](actions/delete-n8n-hook.md) | delete |  |
| [Subscribe n8n Hook](actions/subscribe-n8n-hook.md) | create |  |

### Power Automate Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Power Automate Hook](actions/delete-power-automate-hook.md) | delete |  |
| [Subscribe Power Automate Hook](actions/subscribe-power-automate-hook.md) | create |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create |  |
| [Delete Profile](actions/delete-profile.md) | delete |  |
| [Get Profile](actions/get-profile.md) | read |  |
| [List Profiles](actions/list-profiles.md) | read |  |
| [Update Profile Name](actions/update-profile-name.md) | update |  |
| [Update Profile Text Info](actions/update-profile-text-info.md) | update |  |

### Profile File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Profile File](actions/delete-profile-file.md) | delete |  |
| [Upload Profile File](actions/upload-profile-file.md) | create |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create |  |
| [Get Session](actions/get-session.md) | read |  |
| [List Sessions](actions/list-sessions.md) | read |  |

### Zapier Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Zapier Hook](actions/delete-zapier-hook.md) | delete |  |
| [Subscribe Zapier Hook](actions/subscribe-zapier-hook.md) | create |  |

### Zapier Hook Sample

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zapier Hook Sample](actions/get-zapier-hook-sample.md) | read |  |

