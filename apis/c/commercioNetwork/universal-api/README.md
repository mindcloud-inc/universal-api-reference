# <img src="https://images.mindcloud.co/apps/icons/45789950_1781641901371.png" alt="CommercioNetwork logo" width="28" height="28"> CommercioNetwork: Universal API

CommercioNetwork is a public documents blockchain and tokenization platform with wallet, DID, and document-ledger APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/commercioNetwork/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://commercio.network/
- **Vendor API docs:** https://docs.commercio.network/app_developers/commercioapi-introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Wallet Address](actions/get-wallet-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commercioNetwork/actions/get-wallet-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receipt](actions/create-receipt.md) | create | Creates a receipt process in CommercioNetwork. |
| [Create Shared Document Process](actions/create-shared-document-process.md) | create | Creates a shared document process in CommercioNetwork. |
| [Get Receipt Process](actions/get-receipt-process.md) | read | Retrieves a receipt process from CommercioNetwork. |
| [Get Receipt Process by Document UUID](actions/get-receipt-process-by-document-uuid.md) | read | Retrieves a receipt process from CommercioNetwork by document UUID. |
| [Get Received Receipt by UUID](actions/get-received-receipt-by-uuid.md) | read | Retrieves a received receipt from CommercioNetwork by UUID. |
| [Get Sent Receipt by UUID](actions/get-sent-receipt-by-uuid.md) | read | Retrieves a sent receipt from CommercioNetwork by UUID. |
| [Get Shared Document by UUID](actions/get-shared-document-by-uuid.md) | read | Retrieves a shared document from CommercioNetwork by UUID. |
| [Get Shared Document Process](actions/get-shared-document-process.md) | read | Retrieves a shared document process from CommercioNetwork. |
| [Get Wallet Address](actions/get-wallet-address.md) | read | Retrieves your wallet address from CommercioNetwork. |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves your wallet balance from CommercioNetwork. |
| [Health Check](actions/health-check.md) | read | Retrieves the CommercioNetwork API health status. |
| [List Receipt Processes](actions/list-receipt-processes.md) | read | Retrieves receipt processes from CommercioNetwork. |
| [List Received Documents](actions/list-received-documents.md) | read | Retrieves received shared documents from CommercioNetwork. |
| [List Received Receipts](actions/list-received-receipts.md) | read | Retrieves received receipts from CommercioNetwork. |
| [List Sent Documents](actions/list-sent-documents.md) | read | Retrieves sent shared documents from CommercioNetwork. |
| [List Sent Receipts](actions/list-sent-receipts.md) | read | Retrieves sent receipts from CommercioNetwork. |
| [List Shared Document Processes](actions/list-shared-document-processes.md) | read | Retrieves shared document processes from CommercioNetwork. |
| [List Wallet Transfer Processes](actions/list-wallet-transfer-processes.md) | read | Retrieves wallet transfer processes from CommercioNetwork. |
| [Request SPID Session](actions/request-spid-session.md) | create | Creates a SPID session in CommercioNetwork. |
| [Verify Credentials](actions/verify-credentials.md) | read | Retrieves credential verification details from CommercioNetwork. |

