# Rakuten Advertising: Get commissioning list

Retrieves a commissioning list from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-commissioning-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-commissioning-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-commissioning-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Rakuten commissioning list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "advertiserId": "string",
      "advertiserName": "Ava Chen",
      "goid": "string",
      "id": "string",
      "lastModified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "oid": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertiserId` | string |  |
| `advertiserName` | string |  |
| `goid` | string |  |
| `id` | string |  |
| `lastModified` | date |  |
| `name` | string |  |
| `oid` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /v1/commissioninglists/{listId}` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-commissioning-list.md) for the provider-specific parameters and requirements.

