# Moosend: List Senders

Retrieves senders from Moosend.

```
POST https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-senders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moosend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-senders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-senders/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "2026-05-07T12:00:00.000Z",
      "dkimPublic": "string",
      "dkimVerified": true,
      "dmarcVerified": true,
      "email": "ava@example.com",
      "id": "string",
      "isEnabled": true,
      "isVerified": true,
      "name": "Ava Chen",
      "spfVerified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | date |  |
| `dkimPublic` | string |  |
| `dkimVerified` | boolean |  |
| `dmarcVerified` | boolean |  |
| `email` | string |  |
| `id` | string |  |
| `isEnabled` | boolean |  |
| `isVerified` | boolean |  |
| `name` | string |  |
| `spfVerified` | boolean |  |

## Native endpoint

Through the native Moosend API, this operation is `GET /senders/find_all.json` (base URL `https://api.moosend.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-senders.md) for the provider-specific parameters and requirements.

