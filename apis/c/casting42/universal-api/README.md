# <img src="https://images.mindcloud.co/apps/icons/casting42_1774872607572.png" alt="Casting42 logo" width="28" height="28"> Casting42: Universal API

Manage casting talent records, media, and candidates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/casting42/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://casting42.com
- **Vendor API docs:** https://documenter.getpostman.com/view/24607394/2s9YR6buRP

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Talents](actions/list-talents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/casting42/actions/list-talents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Candidate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Candidate](actions/get-candidate.md) | read | Retrieves a candidate from Casting42 by candidate tag. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create | Creates a Casting42 authentication token from your API key. |

### Talent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Talent](actions/create-talent.md) | create | Creates a new talent in Casting42. |
| [List Talents](actions/list-talents.md) | read | Retrieves all talent records from Casting42. |
| [Search Talents](actions/search-talents.md) | read | Finds Casting42 talents by search criteria. |
| [Update Talent](actions/update-talent.md) | update | Updates an existing talent in Casting42. |

### Talent Audio

| Action | Operation | Description |
| --- | --- | --- |
| [List Talent Audios](actions/list-talent-audios.md) | read | Retrieves audio files for a Casting42 talent. |

### Talent Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Talent Fields](actions/list-talent-fields.md) | read | Retrieves available talent fields from Casting42. |

### Talent Media

| Action | Operation | Description |
| --- | --- | --- |
| [Search Talent Media](actions/search-talent-media.md) | read | Finds talent media in Casting42 by talent tag. |

### Talent Photo

| Action | Operation | Description |
| --- | --- | --- |
| [List Talent Photos](actions/list-talent-photos.md) | read | Retrieves photos for a Casting42 talent. |
| [Optimize Talent Photos](actions/optimize-talent-photos.md) | update | Optimizes photos for a Casting42 talent. |
| [Search Talent Photos](actions/search-talent-photos.md) | read | Finds talent photos in Casting42 by talent tag. |
| [Upload Talent Photo](actions/upload-talent-photo.md) | create | Uploads a photo for a Casting42 talent. |

