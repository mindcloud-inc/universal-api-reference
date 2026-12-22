# GSA Public Comment: List Agency Categories

Retrieves agency categories for an acronym from GSA Public Comment.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-agency-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Public Comment `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-agency-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "acronym": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-agency-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "acronym": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `acronym` | string | yes | Agency acronym, such as FAA. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "attributes": {
            "acronym": "string",
            "category": "string",
            "default": true
          },
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Agency category resources. |
| `data[].attributes.acronym` | string |  |
| `data[].attributes.category` | string |  |
| `data[].attributes.default` | boolean |  |
| `data[].id` | string |  |
| `data[].links.self` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native GSA Public Comment API, this operation is `GET /agency-categories` (base URL `https://api.regulations.gov/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agency-categories.md) for the provider-specific parameters and requirements.

