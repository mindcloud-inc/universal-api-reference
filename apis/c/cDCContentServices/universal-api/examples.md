# CDC Content Services Universal API Examples

These examples use the MindCloud API key and CDC Content Services connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Media

Retrieves media from CDC Content Services by ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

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

See the full [Get Media action reference](actions/get-media.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cDCContentServices/latest/actions/get-media).
