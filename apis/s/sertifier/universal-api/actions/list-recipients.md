# Sertifier: List Recipients

Finds recipients in Sertifier by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/list-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sertifier `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/list-recipients/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sertifier/actions/list-recipients/run', {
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
| `startIndex` | number | no | Default: `0`. |
| `length` | number | no | Default: `10`. |
| `searchTerm` | string | no | Example: `recipient email or name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "externalID": {},
      "id": "string",
      "name": "Ava Chen",
      "profileUrl": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `externalID` | object |  |
| `id` | string |  |
| `name` | string |  |
| `profileUrl` | object |  |

## Native endpoint

Through the native Sertifier API, this operation is `POST /recipient/search` (base URL `https://b2b.sertifier.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-recipients.md) for the provider-specific parameters and requirements.

