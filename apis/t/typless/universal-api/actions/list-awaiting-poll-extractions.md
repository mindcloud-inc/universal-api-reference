# Typless: List Awaiting Poll Extractions



```
POST https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run', {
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
| `customer` | string | no | Optional customer identifier to scope the awaiting poll queue. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extraction_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extraction_ids` | array<string> | List of pending Typless extraction job IDs waiting to be polled. |

## Native endpoint

Through the native Typless API, this operation is `GET /api/v1/awaiting-poll` (base URL `https://developers.typless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-awaiting-poll-extractions.md) for the provider-specific parameters and requirements.

