# Scanova: Export Raw Scan Data



```
POST https://connect.mindcloud.co/v2/universal/apps/scanova/actions/export-raw-scan-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scanova `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scanova/actions/export-raw-scan-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-05-07T12:00:00.000Z",
    "to": "2026-05-07T12:00:00.000Z",
    "fileFormat": "string",
    "filterBy": "qrid",
    "q[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scanova/actions/export-raw-scan-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-05-07T12:00:00.000Z",
      "to": "2026-05-07T12:00:00.000Z",
      "fileFormat": "string",
      "filterBy": "qrid",
      "q[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | Start date for scan data (inclusive). Format: YYYY-MM-DD |
| `to` | date | yes | End date for scan data (inclusive). Format: YYYY-MM-DD. Defaults to current date. |
| `fileFormat` | string | yes | Export file format for the raw data. CSV is ideal for lightweight processing. |
| `filterBy` | list | yes | Filter by QR code ID or tags One of: `qrid`, `tags`. |
| `q[]` | array<string> | yes | Array of QR code IDs (if filter_by is 'qrid') or tags (if filter_by is 'tags') to include in the raw export |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Scanova API returns.

## Native endpoint

Through the native Scanova API, this operation is `POST /analytics/qr/raw/` (base URL `https://management.scanova.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-raw-scan-data.md) for the provider-specific parameters and requirements.

