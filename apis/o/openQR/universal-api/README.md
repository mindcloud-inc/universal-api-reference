# <img src="https://images.mindcloud.co/apps/icons/open-qr_1777569484865.png" alt="OpenQR logo" width="28" height="28"> OpenQR: Universal API

Create, manage, and analyze QR codes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openQR/latest
- **Category:** Marketing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openqr.io/
- **Vendor API docs:** https://docs.openqr.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openQR/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Lists QR logo files in the OpenQR account. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to the OpenQR account. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in OpenQR. |
| [List Folders](actions/list-folders.md) | read | Lists folders in the OpenQR account. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in OpenQR. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call QR Code](actions/create-call-qr-code.md) | create | Creates a call QR code in OpenQR. |
| [Create Static Text QR Code](actions/create-static-text-qr-code.md) | create | Creates a static text QR code in OpenQR. |
| [Create Static URL QR Code](actions/create-static-url-qr-code.md) | create | Creates a static URL QR code in OpenQR. |
| [Create Text QR Code](actions/create-text-qr-code.md) | create | Creates a text QR code in OpenQR. |
| [Create URL QR Code](actions/create-url-qr-code.md) | create | Creates a URL QR code in OpenQR. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from the OpenQR account. |
| [List QR Codes](actions/list-qr-codes.md) | read | Lists QR codes in the OpenQR account. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates an existing QR code in OpenQR. |

