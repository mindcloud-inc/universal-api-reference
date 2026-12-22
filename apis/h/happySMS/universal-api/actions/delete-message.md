# Happy SMS: Delete Message



```
POST https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Happy SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "999999999"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "999999999"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Unique SMS identifier. Default: `999999999`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the SMS was deleted. |
| `id` | number | Identifier of the deleted SMS. |

## Native endpoint

Through the native Happy SMS API, this operation is `DELETE /api/v1/protected/domain/sms/messages/:id` (base URL `https://www.api.nc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-message.md) for the provider-specific parameters and requirements.

