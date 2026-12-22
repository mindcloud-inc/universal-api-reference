# PrintNode: List Computers by Set

Retrieves specific computers from PrintNode by ID set.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-computers-by-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-computers-by-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "computerSet": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-computers-by-set/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "computerSet": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `computerSet` | string | yes | Comma-separated PrintNode computer IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTimestamp": "2026-05-07T12:00:00.000Z",
      "hostname": "Ava Chen",
      "id": 1,
      "inet": "string",
      "inet6": "string",
      "jre": "string",
      "name": "Ava Chen",
      "state": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTimestamp` | date | Timestamp when the computer was first registered. |
| `hostname` | string | Computer host name. |
| `id` | number | Computer identifier. |
| `inet` | string | IPv4 address reported by the client. |
| `inet6` | string | IPv6 address reported by the client. |
| `jre` | string | Java runtime version when present. |
| `name` | string | Computer name reported by PrintNode. |
| `state` | string | Computer connection state. |
| `version` | string | PrintNode client version. |

## Native endpoint

Through the native PrintNode API, this operation is `GET /computers/:computerSet` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-computers-by-set.md) for the provider-specific parameters and requirements.

