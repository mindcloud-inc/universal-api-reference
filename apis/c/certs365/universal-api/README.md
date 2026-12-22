# <img src="https://images.mindcloud.co/apps/icons/certs365_1774886846028.png" alt="Certs 365 logo" width="28" height="28"> Certs 365: Universal API

Digital credential issuance, certificate lifecycle, issuer management, storage, and blockchain verification APIs for Certs 365.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/certs365/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://certs365.io
- **Vendor API docs:** https://help.certs365.io/documentation/api-endpoints/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Issuers](actions/list-issuers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/certs365/actions/list-issuers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Balance](actions/check-balance.md) | read | Retrieves the MATIC balance from Certs 365. |

### Batchcertificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Certificates](actions/get-batch-certificates.md) | read | Retrieves batch certificates from Certs 365 storage. |
| [Issue Batch Certificates](actions/issue-batch-certificates.md) | create | Creates batch certificates in Certs 365 from Excel. |
| [Renew Batch](actions/renew-batch.md) | update | Updates batch certificate expirations in Certs 365. |
| [Update Batch Status](actions/update-batch-status.md) | update | Updates batch certificate statuses in Certs 365. |

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Find Certificate](actions/find-certificate.md) | read | Finds a certificate in Certs 365 by ID or name. |
| [Get Organization Issues](actions/get-organization-issues.md) | read | Retrieves organization-issued certificates from Certs 365. |
| [Get Single Certificates](actions/get-single-certificates.md) | read | Retrieves single certificates from Certs 365 storage. |
| [Issue Certificate](actions/issue-certificate.md) | create | Creates a certificate in Certs 365. |
| [Issue Certificate PDF](actions/issue-certificate-pdf.md) | create | Creates a PDF certificate in Certs 365. |
| [Renew Certificate](actions/renew-certificate.md) | update | Updates a certificate expiration in Certs 365. |
| [Update Certificate Status](actions/update-certificate-status.md) | update | Updates a certificate status in Certs 365. |

### Certificateasset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Certificate Asset](actions/upload-certificate-asset.md) | create | Uploads a certificate asset to Certs 365 storage. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Media File](actions/upload-media-file.md) | create | Uploads a media file to Certs 365 storage. |

### Graphdata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status Graph Data](actions/get-status-graph-data.md) | read | Retrieves monthly status graph data from Certs 365. |
| [Get Yearly Graph Data](actions/get-yearly-graph-data.md) | read | Retrieves yearly issuer graph data from Certs 365. |

### Issuer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Trusted Owner](actions/add-trusted-owner.md) | update | Adds a trusted owner role in Certs 365. |
| [Create And Validate Issuer](actions/create-and-validate-issuer.md) | create | Creates and validates an issuer in Certs 365. |
| [Get Issuer By Email](actions/get-issuer-by-email.md) | read | Retrieves issuer details from Certs 365 by email. |
| [List Issuers](actions/list-issuers.md) | read | Retrieves issuer details from Certs 365. |
| [Remove Trusted Owner](actions/remove-trusted-owner.md) | update | Removes a trusted owner role in Certs 365. |
| [Validate Issuer](actions/validate-issuer.md) | update | Validates an issuer in Certs 365. |

### Issuerlog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issuer Logs](actions/get-issuer-logs.md) | read | Retrieves issuer issue logs from Certs 365. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization details from Certs 365. |

### Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Verification Details](actions/get-verification-details.md) | read | Retrieves course-wise verification details from Certs 365. |

