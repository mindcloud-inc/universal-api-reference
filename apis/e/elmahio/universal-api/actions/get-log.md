# elmah.io: Get Log

Retrieves a log from elmah.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a elmah.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/get-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the log to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "disabled": true,
      "environmentName": "Ava Chen",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `disabled` | boolean |  |
| `environmentName` | string |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native elmah.io API, this operation is `GET /v3/logs/:id` (base URL `https://api.elmah.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-log.md) for the provider-specific parameters and requirements.

