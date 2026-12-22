# Promptmate.io: Get App Result Rows



```
POST https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Promptmate.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/promptmateio/actions/get-app-result-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | The Promptmate app ID whose results should be returned. |
| `jobId` | string | no | Optional Promptmate job ID to narrow the returned results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "responseFields": [
        {}
      ],
      "resultData": [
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
| `appId` | string | Promptmate app ID whose results are returned. |
| `responseFields` | array<object> | Output field definitions for each result row. |
| `resultData` | array<object> | Latest Promptmate result rows for the app. |

## Native endpoint

Through the native Promptmate.io API, this operation is `GET /app-results` (base URL `https://api.promptmate.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-result-rows.md) for the provider-specific parameters and requirements.

