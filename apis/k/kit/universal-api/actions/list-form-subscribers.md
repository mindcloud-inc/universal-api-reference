# Kit: List Form Subscribers

Lists subscribers for a Kit form.

```
POST https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-form-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-form-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "12345"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-form-subscribers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "12345"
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
| `formId` | number | yes | The ID of the form. Example: `12345`. |
| `status` | list | no | Filter subscribers by status. One of: `active`, `all`, `bounced`, `cancelled`, `complained`, `inactive`. |
| `emailAddress` | string | no | Filter by exact email address. Example: `subscriber@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `addedAfter` | date | no | Filter subscribers added after this timestamp. |
| `addedBefore` | date | no | Filter subscribers added before this timestamp. |
| `createdAfter` | date | no | Filter subscribers created after this timestamp. |
| `createdBefore` | date | no | Filter subscribers created before this timestamp. |
| `after` | string | no | Return results after this cursor. Example: `cursor_token`. |
| `before` | string | no | Return results before this cursor. Example: `cursor_token`. |
| `includeTotalCount` | boolean | no | Include total_count in pagination metadata. |
| `perPage` | number | no | Number of results per page. Example: `50`. |
| `sortOrder` | list | no | Sort order for results. One of: `asc`, `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "subscribers": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object | Cursor pagination metadata. |
| `subscribers` | array<object> | List of subscribers for the form. |

## Native endpoint

Through the native Kit API, this operation is `GET /forms/:form_id/subscribers` (base URL `https://api.kit.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-subscribers.md) for the provider-specific parameters and requirements.

