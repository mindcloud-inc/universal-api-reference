# <img src="https://images.mindcloud.co/apps/icons/uniqode_1774557865870.png" alt="Uniqode logo" width="28" height="28"> Uniqode: Universal API

Uniqode is a QR code and engagement platform for managing dynamic and static QR codes, landing pages, forms, media, tags, webhooks, analytics, organizations, and related account assets through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uniqode/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.uniqode.com
- **Vendor API docs:** https://apidocs.uniqode.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniqode/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Landing Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Landing Page](actions/create-landing-page.md) | create | Creates a new landing page in Uniqode. |
| [Get Landing Page](actions/get-landing-page.md) | read | Retrieves a landing page from your Uniqode account. |
| [List Landing Pages](actions/list-landing-pages.md) | read | Retrieves landing pages from your Uniqode account. |
| [Update Landing Page](actions/update-landing-page.md) | update | Updates an existing landing page in Uniqode. |

### Media Object

| Action | Operation | Description |
| --- | --- | --- |
| [Create Media Object](actions/create-media-object.md) | create | Creates a new media object in Uniqode. |
| [Get Media Object](actions/get-media-object.md) | read | Retrieves a media object from your Uniqode account. |
| [List Media Objects](actions/list-media-objects.md) | read | Retrieves media objects from your Uniqode account. |
| [Update Media Object](actions/update-media-object.md) | update | Updates an existing media object in Uniqode. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from your Uniqode account. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your Uniqode account. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Activate QR Code](actions/activate-qr-code.md) | update | Activates a dynamic QR code in Uniqode. |
| [Create Dynamic QR Code (Custom URL)](actions/create-dynamic-qr-code-custom-url.md) | create | Creates a dynamic custom URL QR code in Uniqode. |
| [Create Static QR Code (Website)](actions/create-static-qr-code-website.md) | create | Creates a static website QR code in Uniqode. |
| [Deactivate QR Code](actions/deactivate-qr-code.md) | update | Deactivates a dynamic QR code in Uniqode. |
| [Delete QR Code](actions/delete-qr-code.md) | delete | Deletes an existing QR code from Uniqode. |
| [Download QR Code Image](actions/download-qr-code-image.md) | read | Retrieves QR code image download URLs from Uniqode. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from your Uniqode account. |
| [List QR Codes](actions/list-qr-codes.md) | read | Retrieves QR codes from your Uniqode account. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates an existing QR code in Uniqode. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Uniqode. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Uniqode. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from your Uniqode account. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from your Uniqode account. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Uniqode. |

