# Atriomail: List Forwarders



```
POST https://connect.mindcloud.co/v2/universal/apps/atriomail/actions/list-forwarders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atriomail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atriomail/actions/list-forwarders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atriomail/actions/list-forwarders/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "address": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": 1,
      "domainId": 1,
      "goto": "string",
      "gotoArray": [
        "string"
      ],
      "id": 1,
      "isCatchAll": true,
      "mailcowId": 1,
      "privateComment": "string",
      "publicComment": "string",
      "syncedAt": "2026-05-07T12:00:00.000Z",
      "syncStatus": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `address` | string |  |
| `createdAt` | date |  |
| `createdBy` | number |  |
| `domainId` | number |  |
| `goto` | string |  |
| `gotoArray` | array<string> |  |
| `id` | number |  |
| `isCatchAll` | boolean |  |
| `mailcowId` | number |  |
| `privateComment` | string |  |
| `publicComment` | string |  |
| `syncedAt` | date |  |
| `syncStatus` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Atriomail API, this operation is `GET /forwarders` (base URL `https://system.atriomail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-forwarders.md) for the provider-specific parameters and requirements.

