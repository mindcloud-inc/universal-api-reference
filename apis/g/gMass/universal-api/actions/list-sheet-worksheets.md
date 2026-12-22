# GMass: List Sheet Worksheets

Retrieves worksheets from a connected Google Sheet in GMass.

```
POST https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sheet-worksheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GMass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sheet-worksheets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sheetid": "1A2B3C4D5E"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gMass/actions/list-sheet-worksheets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sheetid": "1A2B3C4D5E"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sheetid` | string | yes | Google Sheet ID to list worksheets for. Example: `1A2B3C4D5E`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "worksheetId": 1,
      "worksheetName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `worksheetId` | number | Google-assigned worksheet ID. |
| `worksheetName` | string | Worksheet tab name. |

## Native endpoint

Through the native GMass API, this operation is `GET /sheets/:sheetid/worksheets` (base URL `https://api.gmass.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sheet-worksheets.md) for the provider-specific parameters and requirements.

