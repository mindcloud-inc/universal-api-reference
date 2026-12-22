# Short.io: Get Link Regions

Retrieves link regions from Short.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-regions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Short.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-regions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-link-regions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | string | no | Domain ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "linkIdString": "https://example.com",
      "name": "Ava Chen",
      "originalURL": "https://example.com",
      "region": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `linkIdString` | string |  |
| `name` | string |  |
| `originalURL` | string |  |
| `region` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Short.io API, this operation is `GET /link_region/:linkId` (base URL `https://api.short.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-regions.md) for the provider-specific parameters and requirements.

