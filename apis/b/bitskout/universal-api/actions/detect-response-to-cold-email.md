# Bitskout: Detect Response to Cold Email

Detects responses to cold emails with Bitskout.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/detect-response-to-cold-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitskout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/detect-response-to-cold-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/detect-response-to-cold-email/run', {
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
| `text` | string | no | Cold email reply text to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputs": {
        "RawJSON": "string",
        "Result": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputs` | object | Cold email response analysis outputs |
| `outputs.RawJSON` | string | Raw JSON |
| `outputs.Result` | string | Analysis result - Interested or not Interested |

## Native endpoint

Through the native Bitskout API, this operation is `POST /actions/cold_response` (base URL `https://api.bitskout.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-response-to-cold-email.md) for the provider-specific parameters and requirements.

