# Bluebarry: Create Landing Page

Creates a new landing page in Bluebarry.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/create-landing-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluebarry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/create-landing-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluebarry/actions/create-landing-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "clonedFrom": "string",
      "cloudflareCustomHostnameId": "Ava Chen",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "creatorId": "string",
      "customDomain": "string",
      "customDomainVerified": true,
      "faviconUrl": "https://example.com",
      "id": "string",
      "modifiedDate": "2026-05-07T12:00:00.000Z",
      "modifierId": "string",
      "name": "Ava Chen",
      "path": "string",
      "reference": "string",
      "sections": [
        {}
      ],
      "seoDescription": "string",
      "seoTitle": "string",
      "status": "string",
      "tenant": "string",
      "tenantId": "string",
      "theme": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clonedFrom` | string |  |
| `cloudflareCustomHostnameId` | string |  |
| `createdDate` | date |  |
| `creatorId` | string |  |
| `customDomain` | string |  |
| `customDomainVerified` | boolean |  |
| `faviconUrl` | string |  |
| `id` | string |  |
| `modifiedDate` | date |  |
| `modifierId` | string |  |
| `name` | string |  |
| `path` | string |  |
| `reference` | string |  |
| `sections` | array<object> |  |
| `seoDescription` | string |  |
| `seoTitle` | string |  |
| `status` | string |  |
| `tenant` | string |  |
| `tenantId` | string |  |
| `theme` | string |  |

## Native endpoint

Through the native Bluebarry API, this operation is `POST /data/LandingPages` (base URL `https://data.bluebarry.ai/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-landing-page.md) for the provider-specific parameters and requirements.

