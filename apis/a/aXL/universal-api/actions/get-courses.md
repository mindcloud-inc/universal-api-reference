# AXL: Get Courses



```
POST https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AXL `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": "{id,name,isPublished}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields": "{id,name,isPublished}"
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
| `fields` | string | yes | Fields to return using AXL field-selection syntax, for example {id,name,isPublished} Default: `{id,name,shortDescription,isPublished,freeAccess,createdDate,updatedDate,studentCount}`. Example: `{id,name,isPublished}`. |
| `search` | string | no | Search phrase for matching courses Example: `Course name or phrase`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AXL API returns.

## Native endpoint

Through the native AXL API, this operation is `GET /course` (base URL `https://app.axl.tech/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-courses.md) for the provider-specific parameters and requirements.

