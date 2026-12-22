# <img src="https://images.mindcloud.co/apps/icons/prembly_1775064954602.png" alt="Prembly logo" width="28" height="28"> Prembly: Universal API

Identity verification, fraud prevention, and background-check APIs for emerging markets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prembly/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://prembly.com
- **Vendor API docs:** https://docs.prembly.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Wallet Balance](actions/get-wallet-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prembly/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Addressverification

| Action | Operation | Description |
| --- | --- | --- |
| [Address Verification](actions/address-verification.md) | create | Creates an address verification in Prembly. |

### Amlscreening

| Action | Operation | Description |
| --- | --- | --- |
| [PEP and Sanction](actions/pep-and-sanction.md) | create | Runs PEP and sanction screening in Prembly. |

### Bankaccount

| Action | Operation | Description |
| --- | --- | --- |
| [Bank Account (Basic)](actions/bank-account-basic.md) | create | Creates a basic bank account verification in Prembly. |

### Bankaccountcomparison

| Action | Operation | Description |
| --- | --- | --- |
| [Account with Name Comparism](actions/account-with-name-comparism.md) | create | Creates account name comparism verification in Prembly. |

### Bulkscan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Fraud Scan Details](actions/get-bulk-fraud-scan-details.md) | read | Retrieves a bulk fraud scan from Prembly. |
| [List Bulk Scan](actions/list-bulk-scan.md) | read | Retrieves bulk fraud scans from Prembly. |

### Candidaterequest

| Action | Operation | Description |
| --- | --- | --- |
| [Create Candidate Request](actions/create-candidate-request.md) | create | Creates a candidate request in Prembly. |
| [Get Candidate Request Detail](actions/get-candidate-request-detail.md) | read | Retrieves a candidate request from Prembly. |
| [List Candidate Requests](actions/list-candidate-requests.md) | read | Retrieves candidate requests from Prembly. |
| [Reinitiate Candidate Request](actions/reinitiate-candidate-request.md) | update | Reinitiates a candidate request in Prembly. |

### Checktype

| Action | Operation | Description |
| --- | --- | --- |
| [List All Check Types](actions/list-all-check-types.md) | read | Retrieves all check types from Prembly. |

### Companysearch

| Action | Operation | Description |
| --- | --- | --- |
| [Company Search By Person](actions/company-search-by-person.md) | create | Creates a company search by person in Prembly. |

### Companyverification

| Action | Operation | Description |
| --- | --- | --- |
| [Company Search With Registration Number](actions/company-search-with-registration-number.md) | create | Creates a company search by registration number in Prembly. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Prembly. |

### Countrychecktype

| Action | Operation | Description |
| --- | --- | --- |
| [List Check Types by Country](actions/list-check-types-by-country.md) | read | Retrieves check types by country from Prembly. |

### Custompackage

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Package](actions/create-custom-package.md) | create | Creates a custom package in Prembly. |
| [Delete Custom Package](actions/delete-custom-package.md) | delete | Deletes a custom package from Prembly. |
| [Get Custom Package Detail](actions/get-custom-package-detail.md) | read | Retrieves a custom package from Prembly. |
| [List Custom Packages](actions/list-custom-packages.md) | read | Retrieves custom packages from Prembly. |
| [Update Custom Package](actions/update-custom-package.md) | update | Updates a custom package in Prembly. |

### Documentverification

| Action | Operation | Description |
| --- | --- | --- |
| [Document Verification](actions/document-verification.md) | create | Creates a document verification in Prembly. |
| [Document Verification with Face](actions/document-verification-with-face.md) | create | Creates document verification with face in Prembly. |

### Facecomparison

| Action | Operation | Description |
| --- | --- | --- |
| [Face Comparison](actions/face-comparison.md) | create | Creates a face comparison in Prembly. |

### Facelivelinesscheck

| Action | Operation | Description |
| --- | --- | --- |
| [Face Liveliness Check](actions/face-liveliness-check.md) | create | Creates a face liveliness check in Prembly. |

### Facescan

| Action | Operation | Description |
| --- | --- | --- |
| [Face Scan](actions/face-scan.md) | create | Creates a face scan in Prembly. |

### Fraudreport

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fraud Report Detail](actions/get-fraud-report-detail.md) | read | Retrieves a fraud report from Prembly. |
| [List Fraud Reports](actions/list-fraud-reports.md) | read | Retrieves fraud reports from Prembly. |
| [Submit Fraud Report](actions/submit-fraud-report.md) | create | Submits a fraud report to Prembly. |

### Geolocationverification

| Action | Operation | Description |
| --- | --- | --- |
| [Geo-location](actions/geo-location.md) | create | Creates a geolocation verification in Prembly. |

### Idscan

| Action | Operation | Description |
| --- | --- | --- |
| [ID Scan](actions/id-scan.md) | create | Creates an ID scan in Prembly. |

### Phoneverification

| Action | Operation | Description |
| --- | --- | --- |
| [Advance Phone Number](actions/advance-phone-number.md) | create | Creates an advanced phone number verification in Prembly. |
| [Basic Phone Number](actions/basic-phone-number.md) | create | Creates a basic phone number verification in Prembly. |

### Sdksession

| Action | Operation | Description |
| --- | --- | --- |
| [Get SDK Session](actions/get-sdk-session.md) | read | Retrieves SDK sessions from Prembly. |

### Systempackage

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Package Detail](actions/get-system-package-detail.md) | read | Retrieves a system package from Prembly. |
| [List System Packages](actions/list-system-packages.md) | read | Retrieves system packages from Prembly. |

### Taxidverification

| Action | Operation | Description |
| --- | --- | --- |
| [Tax Identification Number Check](actions/tax-identification-number-check.md) | create | Creates a tax identification number check in Prembly. |

### Transactionmonitoring

| Action | Operation | Description |
| --- | --- | --- |
| [Transaction Monitoring Screen Transaction](actions/transaction-monitoring-screen-transaction.md) | create | Screens a transaction with Prembly monitoring. |

### Vehicleverification

| Action | Operation | Description |
| --- | --- | --- |
| [VIN/CAR CHASIS](actions/vincar-chasis.md) | create | Creates a VIN or chassis verification in Prembly. |

### Verificationstatus

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification Status](actions/get-verification-status.md) | read | Retrieves a verification status from Prembly. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves a wallet balance from Prembly. |

