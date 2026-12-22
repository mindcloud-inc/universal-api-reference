# <img src="https://images.mindcloud.co/apps/icons/dice-bear_1777576244258.png" alt="DiceBear logo" width="28" height="28"> DiceBear: Universal API

Generate DiceBear 10.x avatars. Public API use is non-commercial; SVG is 50 rps and raster is 10 rps. Commercial or higher-volume use requires self-hosting or provider confirmation; styles have individual licenses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/diceBear/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dicebear.com/
- **Vendor API docs:** https://www.dicebear.com/how-to-use/http-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Avatar Metadata](actions/get-avatar-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleName": "Ava Chen"
  }
}'
```

## Actions (23)

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Adventurer Avatar](actions/generate-adventurer-avatar.md) | read |  |
| [Generate Adventurer Neutral Avatar](actions/generate-adventurer-neutral-avatar.md) | read |  |
| [Generate Avataaars Avatar](actions/generate-avataaars-avatar.md) | read |  |
| [Generate Avataaars Neutral Avatar](actions/generate-avataaars-neutral-avatar.md) | read |  |
| [Generate Avatar Image](actions/generate-avatar-image.md) | read |  |
| [Generate Bottts Avatar](actions/generate-bottts-avatar.md) | read |  |
| [Generate Bottts Neutral Avatar](actions/generate-bottts-neutral-avatar.md) | read |  |
| [Generate Icons Avatar](actions/generate-icons-avatar.md) | read |  |
| [Generate Identicon Avatar](actions/generate-identicon-avatar.md) | read |  |
| [Generate Initials Avatar](actions/generate-initials-avatar.md) | read |  |
| [Generate Lorelei Avatar](actions/generate-lorelei-avatar.md) | read |  |
| [Generate Lorelei Neutral Avatar](actions/generate-lorelei-neutral-avatar.md) | read |  |
| [Generate Open Peeps Avatar](actions/generate-open-peeps-avatar.md) | read |  |
| [Generate Personas Avatar](actions/generate-personas-avatar.md) | read |  |
| [Generate Pixel Art Avatar](actions/generate-pixel-art-avatar.md) | read |  |
| [Generate Pixel Art Neutral Avatar](actions/generate-pixel-art-neutral-avatar.md) | read |  |
| [Generate Rings Avatar](actions/generate-rings-avatar.md) | read |  |
| [Generate Shapes Avatar](actions/generate-shapes-avatar.md) | read |  |
| [Generate Thumbs Avatar](actions/generate-thumbs-avatar.md) | read |  |

### Avatar Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar Metadata](actions/get-avatar-metadata.md) | read |  |

### Avatar Style Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [List Avatar Styles](actions/list-avatar-styles.md) | read |  |

### Avatar Style Options

| Action | Operation | Description |
| --- | --- | --- |
| [Get Style Options](actions/get-style-options.md) | read |  |

### Style Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Style Definition](actions/get-style-definition.md) | read |  |

