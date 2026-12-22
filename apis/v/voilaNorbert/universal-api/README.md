# <img src="https://images.mindcloud.co/apps/icons/voila-norbert_1774899797606.png" alt="VoilaNorbert logo" width="28" height="28"> VoilaNorbert: Universal API

Find work emails and enrich prospect contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voilaNorbert/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.voilanorbert.com/
- **Vendor API docs:** https://api.voilanorbert.com/2018-01-08/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves current account details from VoilaNorbert. |

### Bulk File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk File](actions/get-bulk-file.md) | read | Retrieves a bulk file status from VoilaNorbert. |
| [List Bulk Files](actions/list-bulk-files.md) | read | Retrieves bulk files from VoilaNorbert in chronological order. |
| [Submit Bulk File](actions/submit-bulk-file.md) | create | Submits a bulk email search file to VoilaNorbert. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a single contact from VoilaNorbert. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from VoilaNorbert. |
| [Search By Domain](actions/search-by-domain.md) | create | Finds contacts in VoilaNorbert by domain or company name. |
| [Search By Name](actions/search-by-name.md) | create | Finds a contact in VoilaNorbert by full name and domain. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Credits](actions/get-organization-credits.md) | read | Retrieves current organization credits from VoilaNorbert. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Pause Bulk File](actions/pause-bulk-file.md) | update | Pauses an active bulk file in VoilaNorbert. |
| [Remove Bulk File](actions/remove-bulk-file.md) | delete | Deletes a bulk file from VoilaNorbert. |
| [Resume Bulk File](actions/resume-bulk-file.md) | update | Resumes a paused bulk file in VoilaNorbert. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in VoilaNorbert. |
| [Get List](actions/get-list.md) | read | Retrieves one list from VoilaNorbert. |
| [List Lists](actions/list-lists.md) | read | Retrieves your contact lists from VoilaNorbert. |
| [Update List](actions/update-list.md) | update | Updates an existing list in VoilaNorbert. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves current organization details from VoilaNorbert. |

