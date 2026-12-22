# Pipeless Recommendations: Get Recommended Content

Retrieves recommended content in Pipeless Recommendations.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipeless Recommendations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "1885",
    "object.id": "33",
    "object.type": "user",
    "contentObjectType": "company",
    "primaryPositiveRelationshipType": "liked",
    "primaryNegativeRelationshipType": "disliked",
    "contentTaggedRelationshipType": "categorizedIn",
    "contentTagObjectType": "category"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "1885",
      "object.id": "33",
      "object.type": "user",
      "contentObjectType": "company",
      "primaryPositiveRelationshipType": "liked",
      "primaryNegativeRelationshipType": "disliked",
      "contentTaggedRelationshipType": "categorizedIn",
      "contentTagObjectType": "category"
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
| `object.id` | string | yes | Target object ID. Default: `33`. |
| `object.type` | string | yes | Target object type. Default: `user`. |
| `contentObjectType` | string | yes | Object type to recommend. Default: `company`. |
| `primaryPositiveRelationshipType` | string | yes | Primary positive relationship type. Default: `liked`. |
| `primaryNegativeRelationshipType` | string | yes | Primary negative relationship type. Default: `disliked`. |
| `contentTaggedRelationshipType` | string | yes | Relationship type connecting content to tags. Default: `categorizedIn`. |
| `contentTagObjectType` | string | yes | Object type used for tags. Default: `category`. |
| `limit` | string | no | Maximum number of results. Default: `3`. |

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

Through the native Pipeless Recommendations API, this operation is `GET /v1/apps/:appId/algos/recommendations/content` (base URL `https://api.pipeless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recommended-content.md) for the provider-specific parameters and requirements.

