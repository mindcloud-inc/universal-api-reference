# <img src="https://images.mindcloud.co/apps/icons/favicon_1777490962575.png" alt="ID Analyzer logo" width="28" height="28"> ID Analyzer: Universal API

Identity verification and KYC platform for document OCR, biometric verification, AML screening, KYC profile management, and transaction retrieval.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iDAnalyzer/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.idanalyzer.com/
- **Vendor API docs:** https://developer.idanalyzer.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List KYC Profiles](actions/list-kyc-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/list-kyc-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Document Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create a document template](actions/create-a-document-template.md) | create | Creates a document template in ID Analyzer. |
| [Delete a document template](actions/delete-a-document-template.md) | delete | Deletes a document template from ID Analyzer. |
| [Get a document template](actions/get-a-document-template.md) | read | Retrieves a document template from ID Analyzer. |
| [List document templates](actions/list-document-templates.md) | read | Retrieves document templates from ID Analyzer. |
| [Update a document template](actions/update-a-document-template.md) | update | Updates a document template in ID Analyzer. |

### Docupass Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create a hosted Docupass flow](actions/create-a-hosted-docupass-flow.md) | create | Creates a hosted Docupass flow in ID Analyzer. |
| [Delete a Docupass session](actions/delete-a-docupass-session.md) | delete | Deletes a Docupass session from ID Analyzer. |
| [Get a Docupass session](actions/get-a-docupass-session.md) | read | Retrieves a Docupass session from ID Analyzer. |
| [List Docupass sessions](actions/list-docupass-sessions.md) | read | Retrieves Docupass sessions from ID Analyzer. |

### Generated Document

| Action | Operation | Description |
| --- | --- | --- |
| [Generate a document from a template](actions/generate-a-document-from-a-template.md) | create | Creates a document from a template in ID Analyzer. |

### Kyc Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get a KYC profile](actions/get-akyc-profile.md) | read | Retrieves a KYC profile from ID Analyzer. |
| [List KYC Profiles](actions/list-kyc-profiles.md) | read | Retrieves KYC profiles from ID Analyzer. |

### Ocr Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run a fast OCR document scan](actions/run-a-fast-ocr-document-scan.md) | create | Creates a fast OCR document scan in ID Analyzer. |

### Saved Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a saved transaction](actions/delete-a-saved-transaction.md) | delete | Deletes a saved transaction from ID Analyzer. |
| [Get a saved transaction](actions/get-a-saved-transaction.md) | read | Retrieves a saved transaction from ID Analyzer. |
| [List saved transactions](actions/list-saved-transactions.md) | read | Retrieves saved transactions from ID Analyzer. |
| [Update the final transaction decision](actions/update-the-final-transaction-decision.md) | update | Updates a saved transaction decision in ID Analyzer. |

### Transaction Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export saved transactions](actions/export-saved-transactions.md) | create | Creates a saved transaction export in ID Analyzer. |

### Verification Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Run a full ID verification scan](actions/run-a-full-id-verification-scan.md) | create | Creates a full ID verification scan in ID Analyzer. |

