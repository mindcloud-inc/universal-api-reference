# CDC Content Services: List Media By Tag

Retrieves media by tag from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-by-tag/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CDC Content Services `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-by-tag/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tagId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-by-tag/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tagId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tagId` | number | yes | CDC tag identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alternateImages": [
        {}
      ],
      "alternateText": "string",
      "attribution": "string",
      "author": "string",
      "campaigns": [
        {}
      ],
      "childCount": 1,
      "contentUrl": "https://example.com",
      "dataSize": "string",
      "dateContentAuthored": "2026-05-07T12:00:00.000Z",
      "dateContentPublished": "2026-05-07T12:00:00.000Z",
      "dateContentReviewed": "2026-05-07T12:00:00.000Z",
      "dateContentUpdated": "2026-05-07T12:00:00.000Z",
      "dateModified": "2026-05-07T12:00:00.000Z",
      "datePublished": "2026-05-07T12:00:00.000Z",
      "dateSyndicationCaptured": "2026-05-07T12:00:00.000Z",
      "dateSyndicationUpdated": "2026-05-07T12:00:00.000Z",
      "dateSyndicationVisible": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domainName": "Ava Chen",
      "embedCode": "string",
      "embedUrl": "https://example.com",
      "enclosures": [
        {}
      ],
      "extendedAttributes": {},
      "extension": {},
      "featuredText": "string",
      "geoTags": [
        {}
      ],
      "id": 1,
      "isTopSyndicated": "string",
      "language": {},
      "length": "string",
      "maintainingOrgId": "string",
      "maintainingOrgName": "Ava Chen",
      "mediaType": "string",
      "name": "Ava Chen",
      "noScriptText": "string",
      "owningOrgId": "string",
      "owningOrgName": "Ava Chen",
      "pageCount": "string",
      "parentCount": 1,
      "parents": [
        {}
      ],
      "persistentUrl": "https://example.com",
      "persistentUrlToken": "https://example.com",
      "source": {},
      "sourceUrl": "https://example.com",
      "status": "string",
      "syndicateUrl": "https://example.com",
      "tags": [
        {}
      ],
      "targetUrl": "https://example.com",
      "thumbnailUrl": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alternateImages` | array<object> | Alternate image renditions. |
| `alternateText` | string | Alternate text. |
| `attribution` | string | CDC attribution HTML. |
| `author` | string | Author value from CDC metadata. |
| `campaigns` | array<object> | Campaign metadata. |
| `childCount` | number | Number of child media items. |
| `contentUrl` | string | CDC content endpoint URL. |
| `dataSize` | string | Data size value. |
| `dateContentAuthored` | date | Content authored timestamp. |
| `dateContentPublished` | date | Content published timestamp. |
| `dateContentReviewed` | date | Content reviewed timestamp. |
| `dateContentUpdated` | date | Content updated timestamp. |
| `dateModified` | date | Modified timestamp. |
| `datePublished` | date | Published timestamp. |
| `dateSyndicationCaptured` | date | Syndication captured timestamp. |
| `dateSyndicationUpdated` | date | Syndication updated timestamp. |
| `dateSyndicationVisible` | date | Syndication visible timestamp. |
| `description` | string | Media description. |
| `domainName` | string | Associated domain name. |
| `embedCode` | string | CDC embed code. |
| `embedUrl` | string | CDC embed endpoint URL. |
| `enclosures` | array<object> | Enclosure metadata. |
| `extendedAttributes` | object | Extended CDC attributes. |
| `extension` | object | Extension metadata. |
| `featuredText` | string | Featured text. |
| `geoTags` | array<object> | Geographic tags attached to the media item. |
| `id` | number | CDC media identifier from runtime. |
| `isTopSyndicated` | string | CDC top-syndicated flag value. |
| `language` | object | Language metadata. |
| `length` | string | Length value from CDC metadata. |
| `maintainingOrgId` | string | Maintaining organization identifier. |
| `maintainingOrgName` | string | Maintaining organization name. |
| `mediaType` | string | CDC media type. |
| `name` | string | Media title/name. |
| `noScriptText` | string | No-script fallback text. |
| `owningOrgId` | string | Owning organization identifier. |
| `owningOrgName` | string | Owning organization name. |
| `pageCount` | string | Page count value. |
| `parentCount` | number | Number of parent media items. |
| `parents` | array<object> | Parent media items. |
| `persistentUrl` | string | Persistent CDC API URL. |
| `persistentUrlToken` | string | Persistent URL token. |
| `source` | object | Source metadata. |
| `sourceUrl` | string | Original CDC source URL. |
| `status` | string | Publication status. |
| `syndicateUrl` | string | CDC syndication endpoint URL. |
| `tags` | array<object> | Tags attached to the media item. |
| `targetUrl` | string | Target URL for the media item. |
| `thumbnailUrl` | string | Thumbnail image URL. |
| `url` | string | CDC API URL for this media resource. |

## Native endpoint

Through the native CDC Content Services API, this operation is `GET /v2/resources/tags/[:tagId]/media` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-media-by-tag.md) for the provider-specific parameters and requirements.

