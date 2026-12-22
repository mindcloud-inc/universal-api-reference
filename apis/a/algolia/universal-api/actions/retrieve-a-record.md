# Algolia: Retrieve a Record

Retrieves a record from an Algolia index.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen",
    "objectID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen",
      "objectID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | The name of the Algolia index. |
| `objectID` | string | yes | Unique identifier for the record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand": "string",
      "category": "string",
      "color": "string",
      "isPublished": true,
      "name": "Ava Chen",
      "objectID": "string",
      "price": 1,
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | string |  |
| `category` | string |  |
| `color` | string |  |
| `isPublished` | boolean |  |
| `name` | string |  |
| `objectID` | string |  |
| `price` | number |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native Algolia API, this operation is `GET /1/indexes/:indexName/:objectID` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-a-record.md) for the provider-specific parameters and requirements.

