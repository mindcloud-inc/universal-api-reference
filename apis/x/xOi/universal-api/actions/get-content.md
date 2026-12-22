# XOi: Get Content



```
POST https://connect.mindcloud.co/v2/universal/apps/xOi/actions/get-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XOi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xOi/actions/get-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xOi/actions/get-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contentIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentIds[]` | array<string> | yes | XOi content ids input. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "id": "string",
      "jobIds": [
        {}
      ],
      "lengthBytes": 1,
      "mediaType": "string",
      "orgID": "string",
      "sha256hex": "string",
      "uploadedAt": "string",
      "uploader": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `id` | string |  |
| `jobIds` | array<object> |  |
| `lengthBytes` | number |  |
| `mediaType` | string |  |
| `orgID` | string |  |
| `sha256hex` | string |  |
| `uploadedAt` | string |  |
| `uploader` | string |  |

## Native endpoint

Through the native XOi API, this operation is `POST https://gql-content-external.xoi.io/graphql` (base URL `https://gql-jobs-external.xoi.io/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-content.md) for the provider-specific parameters and requirements.

