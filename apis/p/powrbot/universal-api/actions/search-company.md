# Powrbot: Search Company

Finds a company in Powrbot by company name.

```
POST https://connect.mindcloud.co/v2/universal/apps/powrbot/actions/search-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Powrbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powrbot/actions/search-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powrbot/actions/search-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | yes | Company name to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "search:display_url": "https://example.com",
      "search:snippet": "string",
      "wiki:Industry": [
        "string"
      ],
      "wiki:Website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `search:display_url` | string |  |
| `search:snippet` | string |  |
| `wiki:Industry` | array<string> |  |
| `wiki:Website` | string |  |

## Native endpoint

Through the native Powrbot API, this operation is `GET /search/single/` (base URL `https://powrbot.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-company.md) for the provider-specific parameters and requirements.

