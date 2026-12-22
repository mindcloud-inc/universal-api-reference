# Vybit: List Peeps for Vybit



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-peeps-for-vybit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-peeps-for-vybit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vybitKey": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/list-peeps-for-vybit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vybitKey": "string"
    },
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
| `limit` | number | no | Maximum number of peep records to return. |
| `offset` | number | no | Number of peep records to skip. |
| `search` | string | no | Search peeps by name or email. |
| `vybitKey` | string | yes | The unique key of the owned vybit whose peeps to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessStatus": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "key": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "vybKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessStatus` | string | Access state for the subscription relationship. |
| `createdAt` | date | When the peep record was created. |
| `key` | string | Unique peep identifier. |
| `name` | string | Display name of the subscriber. |
| `updatedAt` | date | When the peep record was last updated. |
| `vybKey` | string | Key of the vybit this peep follows. |

## Native endpoint

Through the native Vybit API, this operation is `GET /peeps/{{vybitKey}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-peeps-for-vybit.md) for the provider-specific parameters and requirements.

