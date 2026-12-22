# <img src="https://images.mindcloud.co/apps/icons/images-15_1774901710075.jpeg" alt="TaxBandits logo" width="28" height="28"> TaxBandits: Universal API

TaxBandits API for tax filing workflows, business management, form status, and related compliance operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/taxBandits/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.taxbandits.com/
- **Vendor API docs:** https://developer.taxbandits.com/docs/apireference/gettingstarted/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### 1099 Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create 1099 Transactions](actions/create1099-transactions.md) | create | Creates 1099 transactions in TaxBandits. |
| [Delete 1099 Transactions](actions/delete1099-transactions.md) | delete | Deletes 1099 transactions from TaxBandits. |
| [List 1099 Transactions](actions/list1099-transactions.md) | read | Retrieves 1099 transactions from TaxBandits. |

### 1099 Transaction Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get 1099 Transactions Report](actions/get1099-transactions-report.md) | read | Retrieves a 1099 transactions report from TaxBandits. |

### Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Business](actions/create-business.md) | create | Creates a new business in TaxBandits. |
| [Delete Business](actions/delete-business.md) | delete | Deletes an existing business from TaxBandits. |
| [Get Business](actions/get-business.md) | read | Retrieves a business from TaxBandits. |
| [Update Business](actions/update-business.md) | update | Updates an existing business in TaxBandits. |

### Business Link

| Action | Operation | Description |
| --- | --- | --- |
| [Request Business by URL](actions/request-business-by-url.md) | read | Retrieves a business request URL from TaxBandits. |

### Form W-9

| Action | Operation | Description |
| --- | --- | --- |
| [Delete W-9](actions/delete-w9.md) | delete | Deletes a W-9 from TaxBandits. |
| [Get W-9](actions/get-w9.md) | read | Retrieves a W-9 from TaxBandits. |
| [List W-9s](actions/list-w9s.md) | read | Retrieves W-9 records from TaxBandits. |

### Form W-9 Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request W-9 by Email](actions/request-w9-by-email.md) | create | Creates a W-9 request by email in TaxBandits. |
| [Request W-9 by URL](actions/request-w9-by-url.md) | create | Creates a W-9 request URL in TaxBandits. |

### Form W-9 Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get W-9 Status](actions/get-w9-status.md) | read | Retrieves W-9 status from TaxBandits. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Record IDs](actions/list-record-ids.md) | read | Retrieves record IDs from TaxBandits. |
| [List Record IDs by Submission ID](actions/list-record-ids-by-submission-id.md) | read | Retrieves record IDs for a submission in TaxBandits. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Submission](actions/cancel-submission.md) | delete | Cancels an existing submission in TaxBandits. |
| [Get Submission ID by Record ID](actions/get-submission-id-by-record-id.md) | read | Retrieves a submission ID by record ID in TaxBandits. |
| [List Submission IDs](actions/list-submission-ids.md) | read | Retrieves submission IDs from TaxBandits. |
| [List Submission IDs by Business](actions/list-submission-ids-by-business.md) | read | Retrieves submission IDs for a business in TaxBandits. |

### Tin Matching Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel TIN Matching Request](actions/cancel-tin-matching-request.md) | update | Cancels a TIN matching request in TaxBandits. |
| [List TIN Matching Requests](actions/list-tin-matching-requests.md) | read | Retrieves TIN matching requests from TaxBandits. |
| [Request TIN Matching](actions/request-tin-matching.md) | create | Creates a TIN matching request in TaxBandits. |

### Tin Matching Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get TIN Matching Status](actions/get-tin-matching-status.md) | read | Retrieves TIN matching request status from TaxBandits. |

### Utility Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read | Retrieves TaxBandits API connection status and version details. |

### Wh Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get WH Certificate](actions/get-wh-certificate.md) | read | Retrieves a withholding certificate from TaxBandits. |

### Wh Certificate Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request WH Certificate by Email](actions/request-wh-certificate-by-email.md) | create | Creates a withholding certificate request by email in TaxBandits. |
| [Request WH Certificate by URL](actions/request-wh-certificate-by-url.md) | create | Creates a withholding certificate request URL in TaxBandits. |

### Wh Certificate Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get WH Certificate Status](actions/get-wh-certificate-status.md) | read | Retrieves withholding certificate status from TaxBandits. |

