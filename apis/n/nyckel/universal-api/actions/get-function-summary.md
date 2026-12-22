# Nyckel: Get Function Summary

Retrieves a function summary from Nyckel.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-function-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyckel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-function-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "functionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-function-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "functionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `functionId` | string | yes | The Nyckel function ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotatedSampleCount": 1,
      "annotatedSampleCountByLabelId": {},
      "sampleCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotatedSampleCount` | number | Annotated samples on the function. |
| `annotatedSampleCountByLabelId` | object | Annotated sample counts grouped by label ID. |
| `sampleCount` | number | Total samples on the function. |

## Native endpoint

Through the native Nyckel API, this operation is `GET /functions/:functionId/summary` (base URL `https://www.nyckel.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-function-summary.md) for the provider-specific parameters and requirements.

