# Pipeless Recommendations: Get Recommended Users To Follow

Retrieves recommended users to follow in Pipeless Recommendations.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-users-to-follow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipeless Recommendations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-users-to-follow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "1885",
    "object.id": "33",
    "object.type": "user",
    "followedRelationshipType": "followed",
    "positiveRelationshipType": "liked",
    "contentTaggedRelationshipType": "categorizedIn",
    "contentObjectType": "company",
    "contentTagObjectType": "category"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipelessRecommendations/actions/get-recommended-users-to-follow/run', {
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
      "followedRelationshipType": "followed",
      "positiveRelationshipType": "liked",
      "contentTaggedRelationshipType": "categorizedIn",
      "contentObjectType": "company",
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
| `object.id` | string | yes | Default: `33`. |
| `object.type` | string | yes | Default: `user`. |
| `followedRelationshipType` | string | yes | Default: `followed`. |
| `positiveRelationshipType` | string | yes | Default: `liked`. |
| `contentTaggedRelationshipType` | string | yes | Default: `categorizedIn`. |
| `contentObjectType` | string | yes | Default: `company`. |
| `contentTagObjectType` | string | yes | Default: `category`. |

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

Through the native Pipeless Recommendations API, this operation is `GET /v1/apps/:appId/algos/recommendations/users-to-follow` (base URL `https://api.pipeless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recommended-users-to-follow.md) for the provider-specific parameters and requirements.

