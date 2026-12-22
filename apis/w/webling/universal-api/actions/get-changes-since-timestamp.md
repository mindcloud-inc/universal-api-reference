# Webling: Get Changes Since Timestamp



```
POST https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-changes-since-timestamp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-changes-since-timestamp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timestamp": "1631167410"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-changes-since-timestamp/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timestamp": "1631167410"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timestamp` | number | yes | Example: `1631167410`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": [
        {}
      ],
      "definitions": [
        {}
      ],
      "deleted": [
        1
      ],
      "objects": [
        {}
      ],
      "quota": true,
      "revision": 1,
      "settings": true,
      "subscription": true,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `context` | array<object> |  |
| `definitions` | array<object> |  |
| `deleted` | array<number> |  |
| `objects` | array<object> |  |
| `quota` | boolean |  |
| `revision` | number |  |
| `settings` | boolean |  |
| `subscription` | boolean |  |
| `version` | number |  |

## Native endpoint

Through the native Webling API, this operation is `GET /changes/:timestamp` (base URL `https://{{credentials.instanceDomain}}/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-changes-since-timestamp.md) for the provider-specific parameters and requirements.

