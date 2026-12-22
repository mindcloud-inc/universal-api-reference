# BunnyCDN: Get User Audit Log

Retrieves BunnyCDN user audit log entries.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-user-audit-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-user-audit-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-user-audit-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Audit log date in Bunny route format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ContinuationToken": "string",
      "HasMoreData": true,
      "Logs": [
        {}
      ],
      "StartToken": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ContinuationToken` | string |  |
| `HasMoreData` | boolean |  |
| `Logs` | array<object> |  |
| `StartToken` | string |  |

## Native endpoint

Through the native BunnyCDN API, this operation is `GET /user/audit/:date` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-audit-log.md) for the provider-specific parameters and requirements.

