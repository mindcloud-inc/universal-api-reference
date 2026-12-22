# CallRail: Get Account

Retrieves an account from CallRail.

```
POST https://connect.mindcloud.co/v2/universal/apps/callRail/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallRail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callRail/actions/get-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `account_id` | string | yes | The CallRail account ID. |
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

Through the native CallRail API, this operation is `GET /v3/a/:account_id.json` (base URL `https://api.callrail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

