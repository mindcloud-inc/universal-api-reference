# Expensify: Export Reports

Retrieves exported reports from Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/export-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/export-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filtersJson": "string",
    "fileExtension": "csv",
    "template": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/export-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filtersJson": "string",
      "fileExtension": "csv",
      "template": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filtersJson` | string | yes | JSON object of combinedReportData filters. |
| `fileExtension` | string | yes | The output file extension. One of: `0`, `1`, `2`, `3`, `4`. Default: `csv`. |
| `template` | string | yes | Freemarker template string used to render the exported report file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileName` | string |  |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-reports.md) for the provider-specific parameters and requirements.

