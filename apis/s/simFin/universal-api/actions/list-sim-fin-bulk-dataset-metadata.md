# SimFin: List SimFin bulk dataset metadata

Retrieves SimFin bulk dataset metadata.

```
POST https://connect.mindcloud.co/v2/universal/apps/simFin/actions/list-sim-fin-bulk-dataset-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimFin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simFin/actions/list-sim-fin-bulk-dataset-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simFin/actions/list-sim-fin-bulk-dataset-metadata/run', {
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
      "access": "string",
      "availability": {},
      "dataset": "string",
      "fileSize": 1,
      "id": 1,
      "lastUpdated": [
        1
      ],
      "market": "string",
      "totalEntries": 1,
      "variant": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access` | string | Access tier for this dataset availability row. |
| `availability` | object | Column availability counts keyed by column name. |
| `dataset` | string | Dataset key. |
| `fileSize` | number | Dataset file size in bytes. |
| `id` | number | SimFin metadata row identifier. |
| `lastUpdated` | array<number> | Last updated timestamp components returned by SimFin. |
| `market` | string | Market code when applicable. |
| `totalEntries` | number | Total rows available in the dataset file. |
| `variant` | string | Dataset variant when applicable. |

## Native endpoint

Through the native SimFin API, this operation is `GET info?type=datasets` (base URL `https://prod.simfin.com/api/bulk-download`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sim-fin-bulk-dataset-metadata.md) for the provider-specific parameters and requirements.

