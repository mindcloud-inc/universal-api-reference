# Schedule It: Delete Resource

Deletes an existing resource from Schedule It.

```
POST https://connect.mindcloud.co/v2/universal/apps/scheduleIt/actions/delete-resource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Schedule It `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scheduleIt/actions/delete-resource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scheduleIt/actions/delete-resource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The resource ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_workspace": "string",
      "message": "string",
      "status": "string",
      "status_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_workspace` | string |  |
| `message` | string |  |
| `status` | string |  |
| `status_code` | string |  |

## Native endpoint

Through the native Schedule It API, this operation is `DELETE /resources/:id` (base URL `https://www.scheduleit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-resource.md) for the provider-specific parameters and requirements.

