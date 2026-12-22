# EventSquare: List Zapier Trigger Examples

Retrieves Zapier trigger examples from EventSquare.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/list-zapier-trigger-examples/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EventSquare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/list-zapier-trigger-examples/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventSquare/actions/list-zapier-trigger-examples/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | The EventSquare trigger type to retrieve example webhook payloads for. One of: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "order": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `order` | object | An example EventSquare order payload for the selected trigger. |
| `type` | string | The webhook trigger type. |

## Native endpoint

Through the native EventSquare API, this operation is `GET /1.0/integrations/zapier/triggers` (base URL `https://api.eventsquare.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-zapier-trigger-examples.md) for the provider-specific parameters and requirements.

