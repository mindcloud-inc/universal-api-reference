# Zoho Recruit: List Notes

Retrieves all notes from Zoho Recruit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Recruit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-notes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/list-notes/run', {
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
| `page` | number | no | Page number of notes to fetch. |
| `perPage` | number | no | Maximum number of notes to fetch per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": {},
      "createdTime": "string",
      "id": "string",
      "modifiedBy": {},
      "modifiedTime": "string",
      "noteContent": "string",
      "noteOwner": {},
      "noteTitle": "string",
      "parentId": {},
      "seModule": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | object |  |
| `createdTime` | string |  |
| `id` | string |  |
| `modifiedBy` | object |  |
| `modifiedTime` | string |  |
| `noteContent` | string |  |
| `noteOwner` | object |  |
| `noteTitle` | string |  |
| `parentId` | object |  |
| `seModule` | string |  |

## Native endpoint

Through the native Zoho Recruit API, this operation is `GET /Notes` (base URL `https://recruit.zoho.com/recruit/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

