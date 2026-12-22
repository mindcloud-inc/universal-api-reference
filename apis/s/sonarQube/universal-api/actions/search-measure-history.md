# SonarQube: Search Measure History

Finds measure history in SonarQube.

```
POST https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/search-measure-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SonarQube `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/search-measure-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "component": "string",
    "metrics": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/search-measure-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "component": "string",
      "component": "string",
      "metrics": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `component` | string | yes | Component key. Required by /api/measures/search_history. |
| `component` | string | yes | Component key. Required by /api/measures/search_history. |
| `metrics` | string | yes | Comma-separated metric keys. Required by /api/measures/search_history. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "measures": [
        {}
      ],
      "paging": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `measures` | array<object> |  |
| `paging` | object |  |

## Native endpoint

Through the native SonarQube API, this operation is `GET /api/measures/search_history` (base URL `https://sonarcloud.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-measure-history.md) for the provider-specific parameters and requirements.

