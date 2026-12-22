# Zoho Recruit: Get Related Records

Retrieves related records from Zoho Recruit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-related-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Recruit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-related-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Ava Chen",
    "recordId": "string",
    "relatedModule": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoRecruit/actions/get-related-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moduleApiName": "Ava Chen",
      "recordId": "string",
      "relatedModule": "string"
    },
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
| `moduleApiName` | string | yes | The Zoho Recruit module API name that owns the related records. |
| `recordId` | string | yes | The unique ID of the base Zoho Recruit record. |
| `relatedModule` | string | yes | The related list API name, such as Attachments or Notes. |
| `ids` | string | no | Comma-separated related record IDs to filter the related-record response. Accepts multiple values in one string, delimited by `,`. |
| `fields` | string | no | Comma-separated field API names to include in the related-record response. |
| `page` | number | no | Page number of related records to fetch. |
| `perPage` | number | no | Maximum number of related records to fetch per page. |
| `sortBy` | string | no | Field API name to sort the related records by. |
| `sortOrder` | string | no | Sort order to apply to the selected sort field. One of: `asc`, `desc`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zoho Recruit API returns.

## Native endpoint

Through the native Zoho Recruit API, this operation is `GET /:moduleApiName/:recordId/:relatedModule` (base URL `https://recruit.zoho.com/recruit/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-related-records.md) for the provider-specific parameters and requirements.

