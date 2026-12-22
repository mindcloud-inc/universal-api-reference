# Pipedream Utils: Helper Functions - Compare Arrays

Compares two arrays or sets in Pipedream Utils.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/compare-arrays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream Utils `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/compare-arrays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "array1": "string",
    "array2": "string",
    "actionType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedreamUtils/actions/compare-arrays/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "array1": "string",
      "array2": "string",
      "actionType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `array1` | list<string> | yes | Array to compare to second array Accepts multiple values as an array. |
| `array2` | list<string> | yes | Array to be compared with first array Accepts multiple values as an array. |
| `actionType` | string | yes | Type of action to perform on the arrays |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pipedream Utils API returns.

## Native endpoint

Through the native Pipedream Utils API, this operation is `GET` (base URL `https://pipedream.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-arrays.md) for the provider-specific parameters and requirements.

