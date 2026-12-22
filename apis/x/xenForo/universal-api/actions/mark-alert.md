# XenForo: Mark Alert

Updates an alert's read or viewed status in XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/mark-alert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/mark-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/mark-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the alert to mark. Example: `123`. |
| `read` | boolean | no | If true, marks the alert as read. |
| `unread` | boolean | no | If true, marks the alert as unread. |
| `viewed` | boolean | no | If true, marks the alert as viewed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |

## Native endpoint

Through the native XenForo API, this operation is `POST /alerts/:id/mark` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-alert.md) for the provider-specific parameters and requirements.

