# <img src="https://images.mindcloud.co/apps/icons/qive_1776776070955.png" alt="Qive logo" width="28" height="28"> Qive: Universal API

Qive is a Brazilian fiscal document automation API for retrieving, uploading, and managing electronic fiscal documents such as NF-e, NFS-e, CT-e, invoices, and related events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qive/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://qive.com.br/
- **Vendor API docs:** https://developers.qive.com.br/docs/get/v1/nfe/received

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Companies](actions/get-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qive/actions/get-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Companies](actions/get-companies.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Properties](actions/list-properties.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Authorized CTes](actions/list-authorized-ctes.md) | read |  |
| [List Authorized NFes](actions/list-authorized-nfes.md) | read |  |
| [List Emitted NFes](actions/list-emitted-nfes.md) | read |  |
| [List Emitted NFSes](actions/list-emitted-nfses.md) | read |  |
| [List NFe Manifests](actions/list-nfe-manifests.md) | read |  |
| [List NFe Manifests V2](actions/list-nfe-manifests-v2.md) | read |  |
| [List Not-Taker CTe-OS](actions/list-not-taker-cte-os.md) | read |  |
| [List Not-Taker CTes](actions/list-not-taker-ctes.md) | read |  |
| [List Received NFes](actions/list-received-nfes.md) | read |  |
| [List Received NFSes](actions/list-received-nfses.md) | read |  |
| [List Received NFSes V2](actions/list-received-nfses-v2.md) | read |  |
| [List Taker CTe-OS](actions/list-taker-cte-os.md) | read |  |
| [List Taker CTes](actions/list-taker-ctes.md) | read |  |
| [List Transporter NFes](actions/list-transporter-nfes.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List CTe Events](actions/list-cte-events.md) | read |  |
| [List CTe Events V2](actions/list-cte-events-v2.md) | read |  |
| [List CTe-OS Events](actions/list-cte-os-events.md) | read |  |
| [List NFe Events V2](actions/list-nfe-events-v2.md) | read |  |
| [List NFSe Events](actions/list-nfse-events.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get DACTe](actions/get-dacte.md) | read |  |
| [Get DACTe-OS](actions/get-dacte-os.md) | read |  |
| [Get DANFe](actions/get-danfe.md) | read |  |
| [Get DANFSe](actions/get-danfse.md) | read |  |
| [Get Emitted NFSe Manual PDF](actions/get-emitted-nfse-manual-pdf.md) | read |  |
| [Get Received NFSe Manual PDF](actions/get-received-nfse-manual-pdf.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get CTe Upload Status](actions/get-cte-upload-status.md) | read |  |
| [Get NFe Manifest Status](actions/get-nfe-manifest-status.md) | read |  |
| [Get NFe Upload Status](actions/get-nfe-upload-status.md) | read |  |

