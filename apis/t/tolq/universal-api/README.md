# <img src="https://images.mindcloud.co/apps/icons/tolq_1775828307945.png" alt="Tolq logo" width="28" height="28"> Tolq: Universal API

Tolq is a translation API for submitting text or file translation jobs, quoting work, ordering approved quotes, and retrieving completed translations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tolq/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tolq.com
- **Vendor API docs:** https://docs.tolq.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Translation Requests](actions/list-translation-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tolq/actions/list-translation-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Quote Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote Request](actions/create-quote-request.md) | create | Creates a quote request in Tolq. |
| [Quote an Uploaded File](actions/quote-an-uploaded-file.md) | create | Creates a quote for an uploaded file in Tolq. |

### Translation Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Translation Request](actions/create-translation-request.md) | create | Creates a translation request in Tolq. |
| [Get Translation Request](actions/get-translation-request.md) | read | Retrieves a translation request from Tolq. |
| [List Translation Requests](actions/list-translation-requests.md) | read | Retrieves translation requests from Tolq. |
| [Order a Quoted Request](actions/order-a-quoted-request.md) | create | Orders a quoted translation request in Tolq. |
| [Order an Uploaded File](actions/order-an-uploaded-file.md) | create | Orders an uploaded file in Tolq. |

### Uploaded File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Uploaded File Info](actions/get-uploaded-file-info.md) | read | Retrieves uploaded file details from Tolq. |
| [Initiate File Upload](actions/initiate-file-upload.md) | create | Initiates a file upload in Tolq. |

