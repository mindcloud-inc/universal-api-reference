# Spondyr: List Event Types

Retrieves event types for a transaction type in Spondyr.

```
POST https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/list-event-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Spondyr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/list-event-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/list-event-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionType` | string | no | Optional transaction type filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "APIStatus": "string",
      "Data": [
        {}
      ],
      "ErrorMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `APIStatus` | string |  |
| `Data` | array<object> | Event types returned by Spondyr. |
| `ErrorMessage` | string |  |

## Native endpoint

Through the native Spondyr API, this operation is `GET /EventTypes` (base URL `https://client.spondyr.io/api/v1.0.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-types.md) for the provider-specific parameters and requirements.

