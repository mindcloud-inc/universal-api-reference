# Linear: Query

Makes an authenticated raw GraphQL request to Linear.

```
POST https://connect.mindcloud.co/v2/universal/apps/linear/actions/query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linear/actions/query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linear/actions/query/run', {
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
| `query` | string | no |  |
| `variables` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "lead": "string",
      "name": "Ava Chen",
      "startDate": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "targetDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `lead` | string |  |
| `name` | string |  |
| `startDate` | date |  |
| `state` | string |  |
| `targetDate` | date |  |

## Native endpoint

Through the native Linear API, this operation is `POST` (base URL `https://api.linear.app/graphql/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query.md) for the provider-specific parameters and requirements.

