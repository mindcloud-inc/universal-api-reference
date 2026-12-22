# Smartsheet: Search Smartsheet

Finds matching items in Smartsheet by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/search-smartsheet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartsheet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/search-smartsheet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSheet/actions/search-smartsheet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scopes` | string | no |  |
| `modifiedSince` | date | no |  |
| `include` | string | no |  |
| `location` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {
          "objectId": 1,
          "objectType": "string",
          "text": "string"
        }
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results[].objectId` | number |  |
| `results[].objectType` | string |  |
| `results[].text` | string |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Smartsheet API, this operation is `GET /search` (base URL `https://api.smartsheet.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-smartsheet.md) for the provider-specific parameters and requirements.

