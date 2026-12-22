# <img src="https://images.mindcloud.co/apps/icons/qryptal_1775057643921.png" alt="Qryptal logo" width="28" height="28"> Qryptal: Universal API

Generate, verify, and manage secure QR codes and documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qryptal/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qryptal.com/
- **Vendor API docs:** https://dash2.qryptal.com/docs/api2-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download QR Code Image](actions/download-qr-code-image.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qryptal/actions/download-qr-code-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "1097580178100010000601672116",
    "codeToken": "C02:rFKsq1dyUmJZZFNze1Jr..."
  }
}'
```

## Actions (4)

### Qryptal Qr Codes

| Action | Operation | Description |
| --- | --- | --- |
| [Download QR Code Image](actions/download-qr-code-image.md) | read |  |
| [Generate EDC QR Code With Attachments](actions/generate-edc-qr-code-with-attachments.md) | create |  |
| [Generate PDC QR Code](actions/generate-pdc-qr-code.md) | create |  |
| [Get QR Code Status](actions/get-qr-code-status.md) | read |  |

