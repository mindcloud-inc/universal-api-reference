# Image-Charts: Create Multi-Color Progress Bar Chart

Creates a multi-color progress bar chart with Image-Charts.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-multi-color-progress-bar-chart/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Image-Charts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-multi-color-progress-bar-chart/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "size": "string",
    "data": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageCharts/actions/create-multi-color-progress-bar-chart/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "size": "string",
      "data": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `size` | string | yes |  |
| `data` | string | yes |  |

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
| `data` | array<number> | Binary image bytes returned by Image-Charts. |
| `type` | string | Node.js buffer type label from the raw binary response wrapper. |

## Native endpoint

Through the native Image-Charts API, this operation is `GET /chart` (base URL `https://image-charts.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-multi-color-progress-bar-chart.md) for the provider-specific parameters and requirements.

