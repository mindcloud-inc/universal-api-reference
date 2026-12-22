# BuildBetter: Get Signal By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/get-signal-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BuildBetter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/get-signal-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildBetter/actions/get-signal-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | BuildBetter signal ID. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "call": {},
      "context": "string",
      "display_ts": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "interview_id": "string",
      "person": {},
      "person_id": "string",
      "sentiment": 1,
      "speaker": 1,
      "summary": "string",
      "types": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `call` | object | Linked call summary. |
| `context` | string | Source context for the signal. |
| `display_ts` | date | Signal display timestamp. |
| `id` | string | BuildBetter signal identifier. |
| `interview_id` | string | Linked call identifier. |
| `person` | object | Linked person summary. |
| `person_id` | string | Linked person identifier. |
| `sentiment` | number | Signal sentiment score. |
| `speaker` | number | Speaker code for the signal. |
| `summary` | string | Signal summary text. |
| `types` | array<object> | Signal type assignments. |

## Native endpoint

Through the native BuildBetter API, this operation is `POST /graphql` (base URL `https://api.buildbetter.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signal-by-id.md) for the provider-specific parameters and requirements.

