# CDC Content Services: List Related Tags

Retrieves related tags from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-related-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CDC Content Services `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-related-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tagId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-related-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tagId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tagId` | number | yes | CDC tag identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "language": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Tag identifier. |
| `language` | string | Tag language. |
| `name` | string | Tag name. |
| `type` | string | Tag type. |

## Native endpoint

Through the native CDC Content Services API, this operation is `GET /v2/resources/tags/[:tagId]/related` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-related-tags.md) for the provider-specific parameters and requirements.

