# Starburst Galaxy: Get OpenSearch catalog



```
POST https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-open-search-catalog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starburst Galaxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-open-search-catalog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "catalogId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starburstGalaxy/actions/get-open-search-catalog/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "catalogId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `catalogId` | string | yes | Starburst Galaxy catalog ID. Docs also support URL-encoded lookup expressions such as name=value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogId": "string",
      "description": "string",
      "name": "Ava Chen",
      "readOnly": true,
      "validate": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogId` | string |  |
| `description` | string |  |
| `name` | string |  |
| `readOnly` | boolean |  |
| `validate` | boolean |  |

## Native endpoint

Through the native Starburst Galaxy API, this operation is `GET /public/api/v1/catalogType/opensearch/catalog/{catalogId}` (base URL `https://mindcloud.galaxy.starburst.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-open-search-catalog.md) for the provider-specific parameters and requirements.

