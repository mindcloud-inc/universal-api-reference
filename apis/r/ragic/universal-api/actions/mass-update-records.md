# Ragic: Mass Update Records

Updates multiple records in Ragic.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/mass-update-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/mass-update-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tabFolderPath": "string",
    "sheetIndex": 1,
    "action[0].field": "609",
    "action[0].value": "Stage3BulkValue"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/mass-update-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tabFolderPath": "string",
      "sheetIndex": 1,
      "action[0].field": "609",
      "action[0].value": "Stage3BulkValue"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tabFolderPath` | string | yes | Folder path segment before the sheet index in the Ragic URL, for example ragic-setup. |
| `sheetIndex` | number | yes | Numeric sheet identifier from the target Ragic resource URL. |
| `recordId` | number | no | Single Ragic record ID to target for the mass operation when you are not using a where filter. |
| `action[0].field` | number | yes | Field ID to update on every selected record. Example: `609`. |
| `action[0].value` | string | yes | New field value to write to the selected records. Example: `Stage3BulkValue`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `where` | string | no | Optional Ragic where clause in the documented `<fieldId>,<operand>,<value>` format for targeting multiple records. Example: `1,eq,apps@mindcloud.co`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `taskId` | string | UUID for tracking the asynchronous Ragic mass operation. |

## Native endpoint

Through the native Ragic API, this operation is `POST /:tabFolderPath/:sheetIndex/massOperation/massUpdate` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mass-update-records.md) for the provider-specific parameters and requirements.

