# Better Proposals: Get Custom Merge Tags

Retrieves custom merge tags from Better Proposals.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-custom-merge-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Proposals `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-custom-merge-tags/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-custom-merge-tags/run', {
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
| `page` | number | no | Page number. Default: 1. Default: `1`. |
| `perPage` | number | no | Results per page. Default: 10. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountID": "string",
      "archived": "string",
      "archivedBy": {},
      "createdBy": "string",
      "cRMSync": "string",
      "cRMTagId": {},
      "cRMTagName": {},
      "dateArchived": "2026-05-07T12:00:00.000Z",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateEdited": "2026-05-07T12:00:00.000Z",
      "editedBy": {},
      "fallback": "string",
      "id": "string",
      "name": "Ava Chen",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountID` | string |  |
| `archived` | string |  |
| `archivedBy` | object |  |
| `createdBy` | string |  |
| `cRMSync` | string |  |
| `cRMTagId` | object |  |
| `cRMTagName` | object |  |
| `dateArchived` | date |  |
| `dateCreated` | date |  |
| `dateEdited` | date |  |
| `editedBy` | object |  |
| `fallback` | string |  |
| `id` | string |  |
| `name` | string |  |
| `tag` | string |  |

## Native endpoint

Through the native Better Proposals API, this operation is `GET /settings/merge_tag` (base URL `https://api.betterproposals.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-custom-merge-tags.md) for the provider-specific parameters and requirements.

