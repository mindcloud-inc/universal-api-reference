# Listclean: Delete List

Deletes a verification list from Listclean.

```
POST https://connect.mindcloud.co/v2/universal/apps/listclean/actions/delete-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Listclean `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listclean/actions/delete-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/listclean/actions/delete-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `list_id` | number | yes | List ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error_code": 1,
      "message": "string",
      "success": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error_code` | number | Provider error code. |
| `message` | string | Delete result message. |
| `success` | number | Provider success flag. |

## Native endpoint

Through the native Listclean API, this operation is `DELETE /lists/:list_id` (base URL `https://api.listclean.xyz/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-list.md) for the provider-specific parameters and requirements.

