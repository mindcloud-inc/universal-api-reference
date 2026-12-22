# TalentLMS: List Branches

Retrieves branches from a TalentLMS domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-branches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-branches/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-branches/run', {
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
| `pageNumber` | number | no | Page number for paginated results. |
| `pageSize` | number | no | Number of records per page (max 100). Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "defaultGroup": {},
      "defaultLocale": "string",
      "defaultTimezone": "string",
      "defaultUserType": {},
      "description": "string",
      "ecommerce": {},
      "id": 1,
      "name": "Ava Chen",
      "ownerId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `defaultGroup` | object |  |
| `defaultLocale` | string |  |
| `defaultTimezone` | string |  |
| `defaultUserType` | object |  |
| `description` | string |  |
| `ecommerce` | object |  |
| `id` | number |  |
| `name` | string |  |
| `ownerId` | number |  |

## Native endpoint

Through the native TalentLMS API, this operation is `GET /branches` (base URL `https://{{credentials.domain}}.talentlms.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-branches.md) for the provider-specific parameters and requirements.

