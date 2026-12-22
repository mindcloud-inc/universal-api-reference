# <img src="https://images.mindcloud.co/apps/icons/column_1776979389542.png" alt="Column logo" width="28" height="28"> Column: Universal API

Open accounts, move money, and manage entities and transfers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/column/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://column.com
- **Vendor API docs:** https://column.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Financial Institutions](actions/list-financial-institutions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Account Number

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Number](actions/create-account-number.md) | create |  |
| [List Account Numbers](actions/list-account-numbers.md) | read |  |

### Ach Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel ACH Transfer](actions/cancel-ach-transfer.md) | update |  |
| [Create ACH Transfer](actions/create-ach-transfer.md) | create |  |
| [Get ACH Transfer](actions/get-ach-transfer.md) | read |  |
| [List ACH Transfers](actions/list-ach-transfers.md) | read |  |

### Ach Transfer Reversal

| Action | Operation | Description |
| --- | --- | --- |
| [Reverse ACH Transfer](actions/reverse-ach-transfer.md) | create |  |

### Additional Requirements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Additional Requirements](actions/get-additional-requirements.md) | read |  |
| [Submit Additional Requirements](actions/submit-additional-requirements.md) | update |  |

### Associated Person

| Action | Operation | Description |
| --- | --- | --- |
| [Link Associated Person](actions/link-associated-person.md) | create |  |
| [List Associated Persons](actions/list-associated-persons.md) | read |  |

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Account](actions/create-bank-account.md) | create |  |
| [Get Bank Account](actions/get-bank-account.md) | read |  |
| [List Bank Accounts](actions/list-bank-accounts.md) | read |  |
| [Update Bank Account](actions/update-bank-account.md) | update |  |

### Book Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Book Transfer](actions/cancel-book-transfer.md) | update |  |
| [Create Book Transfer](actions/create-book-transfer.md) | create |  |
| [Get Book Transfer](actions/get-book-transfer.md) | read |  |
| [List Book Transfers](actions/list-book-transfers.md) | read |  |

### Business Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business Entity](actions/create-business-entity.md) | create |  |
| [Update Business Entity](actions/update-business-entity.md) | update |  |

### Counterparty

| Action | Operation | Description |
| --- | --- | --- |
| [Create Counterparty](actions/create-counterparty.md) | create |  |
| [Get Counterparty](actions/get-counterparty.md) | read |  |
| [List Counterparties](actions/list-counterparties.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Upload Document](actions/upload-document.md) | create |  |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity](actions/get-entity.md) | read |  |
| [List Entities](actions/list-entities.md) | read |  |

### Entity Compliance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity Compliance](actions/get-entity-compliance.md) | read |  |

### Evidence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Evidence With File Upload](actions/create-evidence-with-file-upload.md) | create |  |
| [List Entity Evidence](actions/list-entity-evidence.md) | read |  |

### Financial Institution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Financial Institution](actions/get-financial-institution.md) | read |  |
| [List Financial Institutions](actions/list-financial-institutions.md) | read |  |

### Person Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Entity](actions/create-person-entity.md) | create |  |
| [Update Person Entity](actions/update-person-entity.md) | update |  |

### Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [List All Transfers](actions/list-all-transfers.md) | read |  |

### Wire Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wire Transfer](actions/create-wire-transfer.md) | create |  |
| [Get Wire Transfer](actions/get-wire-transfer.md) | read |  |
| [List Wire Transfers](actions/list-wire-transfers.md) | read |  |

