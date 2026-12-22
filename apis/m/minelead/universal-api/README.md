# <img src="https://images.mindcloud.co/apps/icons/minelead_1775243680389.png" alt="Minelead logo" width="28" height="28"> Minelead: Universal API

Find emails, verify addresses, and manage leads and recipient lists

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/minelead/latest
- **Category:** Marketing
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://minelead.io/
- **Vendor API docs:** https://api.minelead.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minelead/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List History](actions/list-history.md) | read | Retrieves search history from your Minelead account. |

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient List](actions/create-recipient-list.md) | create | Creates a recipient list in Minelead. |
| [List Recipient Lists](actions/list-recipient-lists.md) | read | Retrieves recipient lists from your Minelead account. |
| [Update Recipient List](actions/update-recipient-list.md) | update | Updates a recipient list in Minelead by adding or removing emails. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your Minelead account. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves details for your Minelead account. |
| [Search Company Emails](actions/search-company-emails.md) | read | Finds company emails in Minelead by domain. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead](actions/add-lead.md) | create | Creates a new lead in Minelead. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Minelead. |
| [Detect Disposable Email](actions/detect-disposable-email.md) | read | Checks whether an email address is disposable in Minelead. |
| [Find Professional Email](actions/find-professional-email.md) | read | Finds a professional email in Minelead by name and domain. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from your Minelead account. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Minelead. |
| [Validate Email](actions/validate-email.md) | read | Validates an email address with Minelead. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Tags](actions/generate-tags.md) | create |  |

