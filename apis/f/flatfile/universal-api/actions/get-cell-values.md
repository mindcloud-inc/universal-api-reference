# Flatfile: Get Cell Values

Retrieves record cell values by field in Flatfile.

```
POST https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/get-cell-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flatfile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/get-cell-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "distinct": "true",
    "sheetId": "us_sht_mindcloud_flatfile"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/get-cell-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "distinct": "true",
      "sheetId": "us_sht_mindcloud_flatfile"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `distinct` | string | yes | Must be true to request distinct cell values. Default: `true`. |
| `sheetId` | string | yes | Flatfile sheet ID. Default: `us_sht_mindcloud_flatfile`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Cell value list. |

## Native endpoint

Through the native Flatfile API, this operation is `GET /sheets/:sheetId/cells` (base URL `https://api.x.flatfile.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cell-values.md) for the provider-specific parameters and requirements.

