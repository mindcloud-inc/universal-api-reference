# Nutrient Document Web Services: Analyze Build Request

Analyzes a document build request in Nutrient Document Web Services API.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient Document Web Services `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parts[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parts[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parts[]` | array<object> | yes | Source document parts. |
| `actions[]` | array<object> | no | Build actions to apply. |
| `output` | object | no | Output configuration. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Nutrient Document Web Services API returns.

## Native endpoint

Through the native Nutrient Document Web Services API, this operation is `POST /analyze_build` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-build-request.md) for the provider-specific parameters and requirements.

