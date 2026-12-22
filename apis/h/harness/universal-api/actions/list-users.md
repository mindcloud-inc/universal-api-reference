# Harness: List Users

Retrieves users from Harness.

```
POST https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harness `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-users/run', {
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
| `emails` | list<string> | no | Filter by user emails. |
| `identifiers` | list<string> | no | Filter by user identifiers. |
| `parentFilter` | string | no | Parent-scope filter mode. |
| `searchTerm` | string | no | Search users by name or email. |
| `sortOrders` | string | no | Serialized sort order payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "empty": true,
      "pageIndex": 1,
      "pageItemCount": 1,
      "pageSize": 1,
      "totalItems": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `empty` | boolean | Whether the page has no users. |
| `pageIndex` | number | Zero-based page index. |
| `pageItemCount` | number | Users returned in this page. |
| `pageSize` | number | Requested page size. |
| `totalItems` | number | Total number of users. |
| `totalPages` | number | Total number of pages. |

## Native endpoint

Through the native Harness API, this operation is `POST /ng/api/user/batch` (base URL `https://app.harness.io/gateway`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

