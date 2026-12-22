# Vybit: Get Peep



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-peep/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-peep/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-peep/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | The unique key of the peep to retrieve. |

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

Through the native Vybit API, this operation is `GET /peep/{{key}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-peep.md) for the provider-specific parameters and requirements.

