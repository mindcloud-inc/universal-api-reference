# Port API AI: Get Scorecard

Retrieves a scorecard from Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-scorecard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-scorecard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/get-scorecard/run', {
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
| `blueprintIdentifier` | string | no | The Port blueprint identifier. |
| `scorecardIdentifier` | string | no | The Port scorecard identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ok": true,
      "scorecard": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ok` | boolean |  |
| `scorecard` | object |  |

## Native endpoint

Through the native Port API AI API, this operation is `GET /blueprints/:blueprint_identifier/scorecards/:scorecard_identifier` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scorecard.md) for the provider-specific parameters and requirements.

