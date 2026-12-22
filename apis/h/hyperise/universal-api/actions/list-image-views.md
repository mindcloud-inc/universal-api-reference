# Hyperise: List Image Views

Retrieves image views for an image template in Hyperise.

```
POST https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-views/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-views/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-views/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | string | no | Optional ISO timestamp to fetch impressions since a specific time. |
| `imageHash` | string | yes | The Hyperise image template hash to fetch impressions for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "businessName": "Ava Chen",
          "enrichmentData": {
            "businessName": "Ava Chen",
            "email": "ava@example.com",
            "firstName": "Ava",
            "lastName": "Chen"
          },
          "id": 1,
          "imageName": "Ava Chen",
          "imageUrl": "https://example.com",
          "processedAt": "string"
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
| `data[].businessName` | string |  |
| `data[].enrichmentData.businessName` | string |  |
| `data[].enrichmentData.email` | string |  |
| `data[].enrichmentData.firstName` | string |  |
| `data[].enrichmentData.lastName` | string |  |
| `data[].id` | number |  |
| `data[].imageName` | string |  |
| `data[].imageUrl` | string |  |
| `data[].processedAt` | string |  |

## Native endpoint

Through the native Hyperise API, this operation is `GET /image-impressions` (base URL `https://app.hyperise.io/api/v1/regular`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-image-views.md) for the provider-specific parameters and requirements.

