# Ragic: Patch Record

Partially updates an existing record in Ragic.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/patch-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/patch-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tabFolderPath": "ragic-setup",
    "sheetIndex": "8",
    "recordId": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/patch-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tabFolderPath": "ragic-setup",
      "sheetIndex": "8",
      "recordId": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tabFolderPath` | string | yes | The folder path from the Ragic URL, for example `ragic-setup`. Default: `ragic-setup`. |
| `sheetIndex` | number | yes | The sheet number from the Ragic URL. Default: `8`. |
| `recordId` | number | yes | The record ID from the Ragic record URL. Default: `0`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `doFormula` | boolean | no | Recalculate formulas before saving. |
| `doDefaultValue` | boolean | no | Load default values when updating the record. |
| `doLinkLoad` | string | no | Run Ragic link-and-load logic. Use `true` or `first`. |
| `doWorkflow` | boolean | no | Execute the workflow script associated with this update. |
| `notification` | boolean | no | Send notifications to relevant users. |
| `checkLock` | boolean | no | Check whether the record is locked before updating. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ragic API returns.

## Native endpoint

Through the native Ragic API, this operation is `PATCH /:tabFolderPath/:sheetIndex/:recordId` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/patch-record.md) for the provider-specific parameters and requirements.

