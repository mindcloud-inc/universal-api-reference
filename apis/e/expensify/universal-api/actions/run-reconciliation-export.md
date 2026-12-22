# Expensify: Run Reconciliation Export

Retrieves a reconciliation export from Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/run-reconciliation-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/run-reconciliation-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "startDate": "string",
    "endDate": "string",
    "reconciliationType": "Unreported",
    "fileExtension": "csv"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/run-reconciliation-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "startDate": "string",
      "endDate": "string",
      "reconciliationType": "Unreported",
      "fileExtension": "csv"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain to run reconciliation for. |
| `startDate` | string | yes | The inclusive reconciliation start date in yyyy-mm-dd format. |
| `endDate` | string | yes | The inclusive reconciliation end date in yyyy-mm-dd format. |
| `reconciliationType` | string | yes | Unreported or All. One of: `0`, `1`. Default: `Unreported`. |
| `fileExtension` | string | yes | The reconciliation export format. One of: `0`, `1`, `2`, `3`. Default: `csv`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responseCode": 1,
      "responseMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responseCode` | number |  |
| `responseMessage` | string |  |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-reconciliation-export.md) for the provider-specific parameters and requirements.

