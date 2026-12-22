# CallRail: List Accounts

Retrieves accounts from CallRail.

```
POST https://connect.mindcloud.co/v2/universal/apps/callRail/actions/list-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallRail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callRail/actions/list-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Comma-separated additional account fields to include in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agencyInTrial": true,
      "brandStatus": "string",
      "createdAt": "string",
      "hasZuoraAccount": true,
      "hipaaAccount": true,
      "id": "string",
      "inboundRecordingEnabled": true,
      "name": "Ava Chen",
      "numericId": 1,
      "outboundRecordingEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agencyInTrial` | boolean |  |
| `brandStatus` | string |  |
| `createdAt` | string |  |
| `hasZuoraAccount` | boolean |  |
| `hipaaAccount` | boolean |  |
| `id` | string |  |
| `inboundRecordingEnabled` | boolean |  |
| `name` | string |  |
| `numericId` | number |  |
| `outboundRecordingEnabled` | boolean |  |

## Native endpoint

Through the native CallRail API, this operation is `GET /v3/a.json` (base URL `https://api.callrail.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-accounts.md) for the provider-specific parameters and requirements.

