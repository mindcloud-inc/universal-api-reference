# Productlane: Delete Doc Group

Deletes a doc group from your Productlane help center.

```
POST https://connect.mindcloud.co/v2/universal/apps/productlane/actions/delete-doc-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productlane `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productlane/actions/delete-doc-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "a48ae618-61e4-4ec1-b23a-56ac476c95d5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productlane/actions/delete-doc-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "a48ae618-61e4-4ec1-b23a-56ac476c95d5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Doc group ID to delete. Example: `a48ae618-61e4-4ec1-b23a-56ac476c95d5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isDeleted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isDeleted` | boolean |  |

## Native endpoint

Through the native Productlane API, this operation is `DELETE /docs/groups/{id}` (base URL `https://productlane.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-doc-group.md) for the provider-specific parameters and requirements.

