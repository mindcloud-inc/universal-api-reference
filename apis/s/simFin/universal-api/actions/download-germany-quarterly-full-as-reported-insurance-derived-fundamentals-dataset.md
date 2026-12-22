# SimFin: Download Germany quarterly full as reported insurance derived fundamentals dataset

Retrieves the Germany quarterly full as reported insurance derived fundamentals dataset from SimFin.

```
POST https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-germany-quarterly-full-as-reported-insurance-derived-fundamentals-dataset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimFin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-germany-quarterly-full-as-reported-insurance-derived-fundamentals-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simFin/actions/download-germany-quarterly-full-as-reported-insurance-derived-fundamentals-dataset/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "dataset": "string",
      "downloaded": true,
      "market": "string",
      "variant": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataset` | string | SimFin dataset key requested from the bulk-download API. |
| `downloaded` | boolean | Whether the dataset download request was configured successfully. |
| `market` | string | Market code requested for market-scoped datasets. |
| `variant` | string | Dataset variant when applicable. |

## Native endpoint

Through the native SimFin API, this operation is `GET s3?dataset=derived-insurance&variant=quarterly-full-asreported&market=de` (base URL `https://prod.simfin.com/api/bulk-download`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-germany-quarterly-full-as-reported-insurance-derived-fundamentals-dataset.md) for the provider-specific parameters and requirements.

