# xMatters: Get a person (by id)

Retrieves a person by ID from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-person-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-person-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-a-person-by-id/run', {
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
| `embed` | string | no |  |
| `personId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "externallyOwned": true,
      "firstName": "Ava",
      "id": "string",
      "language": "string",
      "lastLogin": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "licenseType": "string",
      "links": {
        "self": "https://example.com"
      },
      "recipientType": "string",
      "roles": {
        "count": 1,
        "data": [
          {
            "description": "string",
            "id": "string",
            "name": "Ava Chen"
          }
        ],
        "total": 1
      },
      "site": {
        "id": "string",
        "links": {
          "self": "https://example.com"
        },
        "name": "Ava Chen"
      },
      "status": "string",
      "targetName": "Ava Chen",
      "timezone": "string",
      "webLogin": "string",
      "whenCreated": "2026-05-07T12:00:00.000Z",
      "whenUpdated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `externallyOwned` | boolean |  |
| `firstName` | string |  |
| `id` | string |  |
| `language` | string |  |
| `lastLogin` | date |  |
| `lastName` | string |  |
| `licenseType` | string |  |
| `links.self` | string |  |
| `recipientType` | string |  |
| `roles.count` | number |  |
| `roles.data[].description` | string |  |
| `roles.data[].id` | string |  |
| `roles.data[].name` | string |  |
| `roles.total` | number |  |
| `site.id` | string |  |
| `site.links.self` | string |  |
| `site.name` | string |  |
| `status` | string |  |
| `targetName` | string |  |
| `timezone` | string |  |
| `webLogin` | string |  |
| `whenCreated` | date |  |
| `whenUpdated` | date |  |

## Native endpoint

Through the native xMatters API, this operation is `GET people/{personId}` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-person-by-id.md) for the provider-specific parameters and requirements.

