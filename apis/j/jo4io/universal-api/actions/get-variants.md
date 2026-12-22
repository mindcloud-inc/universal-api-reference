# jo4.io: List A/B Test Variants



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-variants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-variants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "de80effb9e48402a83afc77f947f82e4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/get-variants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "de80effb9e48402a83afc77f947f82e4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Default: `de80effb9e48402a83afc77f947f82e4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversionCount": 1,
      "conversionRate": 1,
      "createdTime": 1,
      "destinationUrl": "https://example.com",
      "displayOrder": 1,
      "id": 1,
      "isActive": true,
      "isControl": true,
      "isWinner": true,
      "modifiedTime": 1,
      "name": "Ava Chen",
      "percentage": 1,
      "slug": "string",
      "totalValue": 1,
      "urlId": 1,
      "visitorCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversionCount` | number |  |
| `conversionRate` | number |  |
| `createdTime` | number |  |
| `destinationUrl` | string |  |
| `displayOrder` | number |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `isControl` | boolean |  |
| `isWinner` | boolean |  |
| `modifiedTime` | number |  |
| `name` | string |  |
| `percentage` | number |  |
| `slug` | string |  |
| `totalValue` | number |  |
| `urlId` | number |  |
| `visitorCount` | number |  |

## Native endpoint

Through the native jo4.io API, this operation is `GET /protected/url/:slug/ab-test/variants` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variants.md) for the provider-specific parameters and requirements.

