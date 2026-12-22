# Prerender.io: Update Domains Config

Updates config for a domain in Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-domains-domain-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-domains-domain-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cacheLifetimeHours": 1,
    "domain": "string",
    "onlyServeCacheHits": true,
    "slowRenderTriggerSeconds": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/patch-v3-domains-domain-config/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cacheLifetimeHours": 1,
      "domain": "string",
      "onlyServeCacheHits": true,
      "slowRenderTriggerSeconds": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cacheLifetimeHours` | number | yes |  |
| `domain` | string | yes |  |
| `onlyServeCacheHits` | boolean | yes |  |
| `slowRenderTriggerSeconds` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "avgCacheMinutes": 1,
      "bandwidthAllowed": 1,
      "bandwidthUsed": 1,
      "cacheLifetimeHours": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "numCacheToday": 1,
      "onlyServeCacheHits": true,
      "pagesCount": 1,
      "slowRenderLinkCount": 1,
      "slowRenderTriggerSeconds": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `avgCacheMinutes` | number |  |
| `bandwidthAllowed` | number |  |
| `bandwidthUsed` | number |  |
| `cacheLifetimeHours` | number |  |
| `createdAt` | date |  |
| `numCacheToday` | number |  |
| `onlyServeCacheHits` | boolean |  |
| `pagesCount` | number |  |
| `slowRenderLinkCount` | number |  |
| `slowRenderTriggerSeconds` | number |  |

## Native endpoint

Through the native Prerender.io API, this operation is `PATCH /v3/domains/{domain}/config` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-v3-domains-domain-config.md) for the provider-specific parameters and requirements.

