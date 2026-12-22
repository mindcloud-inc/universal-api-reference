# Statsig: Retrieve Exposures By Dimension

Retrieves exposures by dimension from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-exposures-by-dimension-get-console-v1-experiments-id-dimensional-exposures/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-exposures-by-dimension-get-console-v1-experiments-id-dimensional-exposures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/retrieve-exposures-by-dimension-get-console-v1-experiments-id-dimensional-exposures/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensionType` | string | no | Optional dimension type(s) to filter by (for example metadata.country). |
| `severity` | string | no | Optional severity filter: warning (p-value < 0.01) or failure (p-value < 0.001). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/experiments/{id}/dimensional_exposures` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-exposures-by-dimension-get-console-v1-experiments-id-dimensional-exposures.md) for the provider-specific parameters and requirements.

