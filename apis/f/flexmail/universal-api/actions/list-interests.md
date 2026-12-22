# Flexmail: List Interests

Retrieves available contact interests from Flexmail.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-interests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexmail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-interests/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-interests/run', {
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
| `name` | string | no |  |
| `visibility` | string | no |  |
| `orderBy` | string | no |  |
| `orderDirection` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "label": "string",
      "name": "Ava Chen",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | The description of the interest. |
| `id` | string | The identifier of the interest. |
| `label` | string | The public label of the interest. |
| `name` | string | The internal name of the interest. |
| `visibility` | string | Whether the interest is public or private. |

## Native endpoint

Through the native Flexmail API, this operation is `GET /interests` (base URL `https://api.flexmail.eu`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-interests.md) for the provider-specific parameters and requirements.

