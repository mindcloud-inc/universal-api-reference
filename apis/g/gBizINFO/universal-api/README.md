# <img src="https://images.mindcloud.co/apps/icons/g-biz-info_1776356620463.png" alt="gBizINFO logo" width="28" height="28"> gBizINFO: Universal API

Search and monitor Japanese corporate records and filings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gBizINFO/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://info.gbiz.go.jp
- **Vendor API docs:** https://api.info.gbiz.go.jp/hojin/swagger-ui/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company (v2)](actions/get-company-v2.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gBizINFO/actions/get-company-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "corporateNumber": "string"
  }
}'
```

## Actions (1)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company (v2)](actions/get-company-v2.md) | read | Retrieves company details from gBizINFO by corporate number. |

