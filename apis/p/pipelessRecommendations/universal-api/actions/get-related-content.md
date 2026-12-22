# Pipeless Recommendations: Get Related Content

Retrieves related content in Pipeless Recommendations.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-related-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipeless Recommendations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-related-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "1885",
    "object.id": "Yasu Sushi Bistro",
    "object.type": "company",
    "positiveRel": "liked",
    "contentTaggedObjectType": "category",
    "contentTaggedRelationshipType": "categorizedIn"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-related-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "1885",
      "object.id": "Yasu Sushi Bistro",
      "object.type": "company",
      "positiveRel": "liked",
      "contentTaggedObjectType": "category",
      "contentTaggedRelationshipType": "categorizedIn"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Numeric Pipeless app ID. Default: `1885`. |
| `object.id` | string | yes | Default: `Yasu Sushi Bistro`. |
| `object.type` | string | yes | Default: `company`. |
| `positiveRel` | string | yes | Default: `liked`. |
| `contentTaggedObjectType` | string | yes | Default: `category`. |
| `contentTaggedRelationshipType` | string | yes | Default: `categorizedIn`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "object": {
            "createdOn": "2026-05-07T12:00:00.000Z",
            "id": "string",
            "modifiedOn": "2026-05-07T12:00:00.000Z",
            "type": "string"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].object.createdOn` | date |  |
| `items[].object.id` | string |  |
| `items[].object.modifiedOn` | date |  |
| `items[].object.type` | string |  |

## Native endpoint

Through the native Pipeless Recommendations API, this operation is `GET /v1/apps/:appId/algos/recommendations/related-content` (base URL `https://api.pipeless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-related-content.md) for the provider-specific parameters and requirements.

