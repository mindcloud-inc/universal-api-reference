# Prerender.io: List Seo Score Summary

Retrieves an SEO score summary from Prerender.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-seo-score-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prerender.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-seo-score-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prerenderio/actions/get-v3-seo-score-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "averageScore": 1,
      "domain": "string",
      "good": 1,
      "needsImprovement": 1,
      "poor": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averageScore` | number |  |
| `domain` | string |  |
| `good` | number |  |
| `needsImprovement` | number |  |
| `poor` | number |  |

## Native endpoint

Through the native Prerender.io API, this operation is `GET /v3/seo/score/summary` (base URL `https://api.prerender.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-v3-seo-score-summary.md) for the provider-specific parameters and requirements.

