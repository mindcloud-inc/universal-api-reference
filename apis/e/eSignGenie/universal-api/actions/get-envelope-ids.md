# eSign Genie: Get Envelope Ids

Retrieves envelope IDs from eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateFrom": "2026-05-07T12:00:00.000Z",
    "dateTo": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateFrom": "2026-05-07T12:00:00.000Z",
      "dateTo": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | date | yes | Start date for the envelope search range. |
| `dateTo` | date | yes | End date for the envelope search range. |
| `status` | string | no | Optional Foxit eSign envelope status to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allFolderIds": [
        1
      ],
      "message": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allFolderIds[]` | number |  |
| `message` | string |  |
| `result` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `GET /folders/getAllFolderIdsByStatus` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-envelope-ids.md) for the provider-specific parameters and requirements.

