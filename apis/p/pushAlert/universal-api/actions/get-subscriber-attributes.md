# PushAlert: Get Subscriber Attributes



```
POST https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-subscriber-attributes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PushAlert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-subscriber-attributes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushAlert/actions/get-subscriber-attributes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriber` | string | yes | Subscriber ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "msg": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object | Key-value attributes returned for the subscriber. |
| `msg` | string | Provider message returned when the lookup cannot be completed. |
| `success` | boolean | Whether the subscriber attribute lookup succeeded. |

## Native endpoint

Through the native PushAlert API, this operation is `POST /rest/v2/web-push/attribute/get` (base URL `https://api.pushalert.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber-attributes.md) for the provider-specific parameters and requirements.

