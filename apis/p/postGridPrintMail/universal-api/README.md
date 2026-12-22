# <img src="https://images.mindcloud.co/apps/icons/post-grid-print-mail_1773930822984.png" alt="PostGrid Print & Mail logo" width="28" height="28"> PostGrid Print & Mail: Universal API

Create, send, and track direct mail, templates, and contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postGridPrintMail/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.postgrid.com/
- **Vendor API docs:** https://docs.postgrid.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postGridPrintMail/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Account](actions/create-bank-account.md) | create | Creates a bank account in PostGrid Print & Mail. |
| [Get Bank Account](actions/get-bank-account.md) | read | Retrieves a bank account from PostGrid Print & Mail. |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves bank accounts from PostGrid Print & Mail. |

### Cheque

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Cheque](actions/cancel-cheque.md) | delete | Cancels a cheque in PostGrid Print & Mail. |
| [Create Cheque](actions/create-cheque.md) | create | Creates a cheque in PostGrid Print & Mail. |
| [Get Cheque](actions/get-cheque.md) | read | Retrieves a cheque from PostGrid Print & Mail. |
| [List Cheques](actions/list-cheques.md) | read | Retrieves cheques from PostGrid Print & Mail. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in PostGrid Print & Mail. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from PostGrid Print & Mail. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from PostGrid Print & Mail. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from PostGrid Print & Mail. |

### Letter

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Letter](actions/cancel-letter.md) | delete | Cancels a letter in PostGrid Print & Mail. |
| [Create Letter](actions/create-letter.md) | create | Creates a letter in PostGrid Print & Mail. |
| [Get Letter](actions/get-letter.md) | read | Retrieves a letter from PostGrid Print & Mail. |
| [List Letters](actions/list-letters.md) | read | Retrieves letters from PostGrid Print & Mail. |

### Postcard

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Postcard](actions/cancel-postcard.md) | delete | Cancels a postcard in PostGrid Print & Mail. |
| [Create Postcard](actions/create-postcard.md) | create | Creates a postcard in PostGrid Print & Mail. |
| [Get Postcard](actions/get-postcard.md) | read | Retrieves a postcard from PostGrid Print & Mail. |
| [List Postcards](actions/list-postcards.md) | read | Retrieves postcards from PostGrid Print & Mail. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in PostGrid Print & Mail. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from PostGrid Print & Mail. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from PostGrid Print & Mail. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from PostGrid Print & Mail. |
| [Update Template](actions/update-template.md) | update | Updates a template in PostGrid Print & Mail. |

