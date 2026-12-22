# Podio: List Top Spaces

Retrieves top spaces from Podio.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-top-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-top-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/list-top-spaces/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | The max number of spaces to be returned. Example: `6`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "itemAccountingInfo": {},
      "name": "Ava Chen",
      "org": {},
      "orgId": 1,
      "sharefileVaultUrl": "https://example.com",
      "spaceId": 1,
      "type": "string",
      "url": "https://example.com",
      "urlLabel": "https://example.com",
      "v8EngineUpdated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemAccountingInfo` | object |  |
| `name` | string |  |
| `org` | object |  |
| `orgId` | number |  |
| `sharefileVaultUrl` | string |  |
| `spaceId` | number |  |
| `type` | string |  |
| `url` | string |  |
| `urlLabel` | string |  |
| `v8EngineUpdated` | boolean |  |

## Native endpoint

Through the native Podio API, this operation is `GET /space/top/` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-top-spaces.md) for the provider-specific parameters and requirements.

