# Image-Charts: Create Doughnut Chart With Inside Label

Creates a doughnut chart with an inside label using Image-Charts.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-doughnut-chart-with-inside-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Image-Charts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-doughnut-chart-with-inside-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "size": "string",
    "data": "string",
    "labels": "string",
    "legend": "string",
    "insideLabel": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-doughnut-chart-with-inside-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "size": "string",
      "data": "string",
      "labels": "string",
      "legend": "string",
      "insideLabel": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `size` | string | yes | Chart size in pixels, for example 300x200. |
| `data` | string | yes | Chart data in Image-Charts format. |
| `labels` | string | yes | Slice labels separated by pipes. |
| `legend` | string | yes | Legend entries separated by pipes. |
| `insideLabel` | string | yes | Label shown inside the doughnut chart. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> |  |
| `type` | string |  |

## Native endpoint

Through the native Image-Charts API, this operation is `GET /chart` (base URL `https://image-charts.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-doughnut-chart-with-inside-label.md) for the provider-specific parameters and requirements.

