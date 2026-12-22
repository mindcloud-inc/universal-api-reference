# Get a Newsletter: List Contacts

Lists contacts in Get a Newsletter.

```
POST https://connect.mindcloud.co/v2/universal/apps/getANewsletter/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Get a Newsletter `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getANewsletter/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/getANewsletter/actions/list-contacts/run', {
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
| `page` | number | no |  |
| `ordering` | string | no |  |
| `searchEmail` | string | no |  |
| `searchName` | string | no |  |
| `lists[]` | array<string> | no |  |
| `updatedLt` | date | no |  |
| `updatedGt` | date | no |  |
| `updatedYear` | number | no |  |
| `updatedMonth` | number | no |  |
| `updatedDay` | number | no |  |
| `createdLt` | date | no |  |
| `createdGt` | date | no |  |
| `createdYear` | number | no |  |
| `createdMonth` | number | no |  |
| `createdDay` | number | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Get a Newsletter API returns.

## Native endpoint

Through the native Get a Newsletter API, this operation is `GET /contacts/` (base URL `https://api.getanewsletter.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

