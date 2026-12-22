# BoardCRM: Export Deals

Exports deal records from the BoardCRM workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/boardCRM/actions/export-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoardCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boardCRM/actions/export-deals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boardCRM/actions/export-deals/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateColumn` | string | no | Date field to filter exported deals by. |
| `dateFrom` | string | no | Start datetime for the export window. |
| `dateTo` | string | no | End datetime for the export window. |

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
| `data` | array<number> |  |
| `type` | string |  |

## Native endpoint

Through the native BoardCRM API, this operation is `POST /offer/export` (base URL `https://api.boardcrm.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-deals.md) for the provider-specific parameters and requirements.

