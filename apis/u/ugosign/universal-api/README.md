# <img src="https://images.mindcloud.co/apps/icons/ugosign_1775657815122.png" alt="Ugosign logo" width="28" height="28"> Ugosign: Universal API

Ugosign: Manage contacts, contracts, envelopes, and signatures

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ugosign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ugosign.com
- **Vendor API docs:** https://app.ugosign.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ugosign/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Ugosign. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Ugosign. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Ugosign. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Ugosign. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Ugosign. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract](actions/create-contract.md) | create | Creates a new contract in Ugosign. |
| [Delete Contract](actions/delete-contract.md) | delete | Deletes a contract from Ugosign. |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from Ugosign. |
| [Get Contract Custom Vars](actions/get-contract-custom-vars.md) | read | Retrieves a contract's custom variables from Ugosign. |
| [List Contracts](actions/list-contracts.md) | read | Retrieves contracts from Ugosign. |
| [Search Contracts](actions/search-contracts.md) | read | Finds a contract in Ugosign by ID or text. |
| [Update Contract](actions/update-contract.md) | update | Updates an existing contract in Ugosign. |

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Create Envelope](actions/create-envelope.md) | create | Creates a new envelope in Ugosign. |
| [Create Quick Envelope](actions/create-quick-envelope.md) | create | Creates a contact, contract, and envelope in Ugosign. |
| [Get Envelope](actions/get-envelope.md) | read | Retrieves an envelope from Ugosign. |
| [List Envelopes](actions/list-envelopes.md) | read | Retrieves envelopes from Ugosign. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Ugosign. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Ugosign. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves members from Ugosign. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization summary from Ugosign. |

