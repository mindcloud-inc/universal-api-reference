# Follow Up Boss - Legacy: List Events

Retrieves events from Follow Up Boss - Legacy.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBoss/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss - Legacy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBoss/actions/list-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBoss/actions/list-events/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createDate` | string | no |  |
| `hasProperty` | boolean | no |  |
| `next` | string | no |  |
| `personId` | int32 | no |  |
| `propertyAddress` | string | no |  |
| `type` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "message": "string",
      "occurred": "2026-05-07T12:00:00.000Z",
      "pageDuration": 1,
      "pageUrl": "https://example.com",
      "personId": 1,
      "property": {
        "city": "string",
        "code": "string",
        "forRent": 1,
        "id": 1,
        "lat": 1,
        "lng": 1,
        "lot": "string",
        "mlsNumber": "string",
        "price": "string",
        "state": "string",
        "street": "string",
        "type": "string",
        "url": "https://example.com"
      },
      "source": "string",
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `description` | string |  |
| `id` | number |  |
| `message` | string |  |
| `occurred` | date |  |
| `pageDuration` | number |  |
| `pageUrl` | string |  |
| `personId` | number |  |
| `property.city` | string |  |
| `property.code` | string |  |
| `property.forRent` | number |  |
| `property.id` | number |  |
| `property.lat` | number |  |
| `property.lng` | number |  |
| `property.lot` | string |  |
| `property.mlsNumber` | string |  |
| `property.price` | string |  |
| `property.state` | string |  |
| `property.street` | string |  |
| `property.type` | string |  |
| `property.url` | string |  |
| `source` | string |  |
| `type` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Follow Up Boss - Legacy API, this operation is `GET events` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

