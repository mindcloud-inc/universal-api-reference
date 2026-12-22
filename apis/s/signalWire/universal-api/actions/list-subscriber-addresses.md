# SignalWire: List Subscriber Addresses

Retrieves subscriber addresses from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-subscriber-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-subscriber-addresses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-subscriber-addresses/run', {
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
| `id` | string | yes | Unique ID of a Subscriber Address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "links": {
        "first": "https://example.com",
        "next": "https://example.com",
        "prev": "https://example.com",
        "self": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | An array of objects that contain a list of Subscriber addresses |
| `links.first` | string | Link to the first page |
| `links.next` | string | Link to the next page |
| `links.prev` | string | Link of the previous page |
| `links.self` | string | Link of the current page |

## Native endpoint

Through the native SignalWire API, this operation is `GET /fabric/resources/subscribers/{id}/addresses` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscriber-addresses.md) for the provider-specific parameters and requirements.

