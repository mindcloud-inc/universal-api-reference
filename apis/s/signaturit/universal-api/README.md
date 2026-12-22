# <img src="https://images.mindcloud.co/apps/icons/idsr-s2w3t-e-1773857484734_1773857491971.jpeg" alt="Signaturit logo" width="28" height="28"> Signaturit: Universal API

Send, sign, and manage agreements and certified messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signaturit/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.signaturit.com/
- **Vendor API docs:** https://docs.signaturit.com/api/latest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits](actions/get-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Certified Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Certified Email](actions/get-certified-email.md) | read | Retrieves a certified email from Signaturit. |
| [List Certified Emails](actions/list-certified-emails.md) | read | Retrieves certified emails from Signaturit. |

### Certified Sms

| Action | Operation | Description |
| --- | --- | --- |
| [List Certified SMS](actions/list-certified-sms.md) | read | Retrieves certified SMS messages from Signaturit. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Signaturit. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Signaturit. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Signaturit. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Signaturit. |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves account credits from Signaturit. |

### Event Hook

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Hooks](actions/list-event-hooks.md) | read | Retrieves event hooks from Signaturit. |

### Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signature](actions/get-signature.md) | read | Retrieves a signature from Signaturit. |
| [List Signatures](actions/list-signatures.md) | read | Retrieves signatures from Signaturit. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Signaturit. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes an existing subscription from Signaturit. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Signaturit. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Signaturit. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Signaturit. |
| [List Templates V4](actions/list-templates-v4.md) | read | Retrieves templates from Signaturit V4 API. |

