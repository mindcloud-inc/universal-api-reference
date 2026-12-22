# Flatfile: Bulk Update Records

Bulk updates matching records in a Flatfile sheet.

```
POST https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/bulk-update-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flatfile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/bulk-update-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldUpdates": [
      {
        "value": "processed",
        "fieldKey": "status"
      }
    ],
    "sheetId": "us_sht_mindcloud_flatfile"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/bulk-update-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldUpdates": [{"value":"processed","fieldKey":"status"}],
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
| `fieldUpdates` | string | yes | Field updates payload. Default: `[{"value":"processed","fieldKey":"status"}]`. |
| `sheetId` | string | yes | Flatfile sheet identifier. Default: `us_sht_mindcloud_flatfile`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Bulk update result. |

## Native endpoint

Through the native Flatfile API, this operation is `PATCH /sheets/:sheetId/records/bulk-update` (base URL `https://api.x.flatfile.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-update-records.md) for the provider-specific parameters and requirements.

