# Happy SMS: Delete Messages Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-messages-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Happy SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-messages-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryFilter": "id==999999999"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-messages-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryFilter": "id==999999999"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryFilter` | string | yes | RSQL filter expression selecting messages to delete. Default: `id==999999999`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "queryFilter": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the matching messages were deleted. |
| `queryFilter` | string | Filter used to select deleted messages. |

## Native endpoint

Through the native Happy SMS API, this operation is `DELETE /api/v1/protected/domain/sms/bulk/messages` (base URL `https://www.api.nc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-messages-batch.md) for the provider-specific parameters and requirements.

