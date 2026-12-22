# <img src="https://images.mindcloud.co/apps/icons/bitly_1773245973497.png" alt="Bitly logo" width="28" height="28"> Bitly: Universal API

Shorten, manage, and analyze Bitly links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bitly/latest
- **Category:** Marketing
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bitly.com
- **Vendor API docs:** https://dev.bitly.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Expand Bitlink](actions/expand-bitlink.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/expand-bitlink/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Bitlink

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Group Bitlinks](actions/bulk-update-group-bitlinks.md) | update | Updates tags or archives multiple group bitlinks in Bitly. |
| [Delete Bitlink](actions/delete-bitlink.md) | delete | Deletes an unedited hash bitlink from Bitly. |
| [Expand Bitlink](actions/expand-bitlink.md) | read | Retrieves the long URL for a Bitly bitlink. |
| [Get Bitlink](actions/get-bitlink.md) | read | Retrieves a bitlink from your Bitly account. |
| [Get Sorted Bitlinks](actions/get-sorted-bitlinks.md) | read | Retrieves sorted bitlinks for a group in Bitly. |
| [List Group Bitlinks](actions/list-group-bitlinks.md) | read | Retrieves bitlinks for a group in Bitly. |
| [Shorten Link](actions/shorten-link.md) | create | Creates a shortened link in Bitly. |

### Bsd

| Action | Operation | Description |
| --- | --- | --- |
| [List BSDs](actions/list-bsds.md) | read | Retrieves branded short domains from Bitly. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from your Bitly account. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from your Bitly account. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Bitly. |

### Group Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Preferences](actions/get-group-preferences.md) | read | Retrieves group preferences from your Bitly account. |
| [Update Group Preferences](actions/update-group-preferences.md) | update | Updates existing group preferences in Bitly. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from your Bitly account. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from your Bitly account. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Full Bitlink](actions/create-full-bitlink.md) | create | Creates a bitlink in Bitly with additional parameters. |
| [Get Group Feature Usage](actions/get-group-feature-usage.md) | read | Retrieves feature usage for a Bitly group. |
| [Get OAuth App](actions/get-oauth-app.md) | read | Retrieves an OAuth app from Bitly. |
| [Get Organization Shorten Counts By Group](actions/get-organization-shorten-counts-by-group.md) | read | Retrieves organization shorten counts by group in Bitly. |
| [Get QR Code](actions/get-qr-code.md) | read | Retrieves a QR code from Bitly. |
| [Get QR Code Image](actions/get-qr-code-image.md) | read | Retrieves a QR code image from Bitly. |
| [List Group QR Codes](actions/list-group-qr-codes.md) | read | Retrieves QR codes for a group in Bitly. |
| [Update Bitlink](actions/update-bitlink.md) | update | Updates an existing bitlink in Bitly. |
| [Update QR Code](actions/update-qr-code.md) | update | Updates an existing QR code in Bitly. |

### Plan Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Plan Limits](actions/get-organization-plan-limits.md) | read | Retrieves organization plan limits from Bitly. |

### Platform Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Platform Limits](actions/get-platform-limits.md) | read | Retrieves platform limits from your Bitly account. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Tags](actions/list-group-tags.md) | read | Retrieves tags for a group in Bitly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current authenticated Bitly user. |

