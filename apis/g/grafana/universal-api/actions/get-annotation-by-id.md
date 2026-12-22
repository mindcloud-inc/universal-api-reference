# Grafana: Get Annotation By ID

Retrieves an annotation from Grafana by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-annotation-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-annotation-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "annotationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-annotation-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "annotationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `annotationId` | number | yes | The annotation ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alertId": 1,
      "dashboardId": 1,
      "id": 1,
      "text": "string",
      "time": 1,
      "timeEnd": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alertId` | number |  |
| `dashboardId` | number |  |
| `id` | number |  |
| `text` | string |  |
| `time` | number |  |
| `timeEnd` | number |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /annotations/:annotation_id` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-annotation-by-id.md) for the provider-specific parameters and requirements.

