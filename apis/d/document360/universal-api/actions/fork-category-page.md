# Document360: Fork Category Page



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/fork-category-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/fork-category-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": "string",
    "versionNumber": 1,
    "userId": "string",
    "langCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/fork-category-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": "string",
      "versionNumber": 1,
      "userId": "string",
      "langCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | string | yes | The ID of the category |
| `versionNumber` | number | yes | Category page version number to fork |
| `userId` | string | yes | Team account ID performing the fork |
| `langCode` | string | yes | Language code of the category page |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseVersion": 1,
      "createdAt": "string",
      "createdBy": "string",
      "modifiedAt": "string",
      "profileUrl": "https://example.com",
      "status": 1,
      "versionNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseVersion` | number |  |
| `createdAt` | string |  |
| `createdBy` | string |  |
| `modifiedAt` | string |  |
| `profileUrl` | string |  |
| `status` | number |  |
| `versionNumber` | number |  |

## Native endpoint

Through the native Document360 API, this operation is `PUT /v2/Categories/:categoryId/fork` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fork-category-page.md) for the provider-specific parameters and requirements.

