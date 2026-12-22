# Chuck Norris: Get Random Fact



```
POST https://connect.mindcloud.co/v2/universal/apps/chuckNorris/actions/get-random-fact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chuck Norris `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chuckNorris/actions/get-random-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chuckNorris/actions/get-random-fact/run', {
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
| `category` | string | no | Optional category or comma-separated categories returned by List Fact Categories. |
| `name` | string | no | Optional name used to personalize the returned fact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        "string"
      ],
      "created_at": "string",
      "icon_url": "https://example.com",
      "id": "string",
      "updated_at": "string",
      "url": "https://example.com",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<string> | Categories assigned to the fact. |
| `created_at` | string | Provider creation timestamp. |
| `icon_url` | string | Provider icon URL. |
| `id` | string | Provider fact identifier. |
| `updated_at` | string | Provider update timestamp. |
| `url` | string | Provider fact URL. |
| `value` | string | Fact text. |

## Native endpoint

Through the native Chuck Norris API, this operation is `GET /jokes/random` (base URL `https://api.chucknorris.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-fact.md) for the provider-specific parameters and requirements.

