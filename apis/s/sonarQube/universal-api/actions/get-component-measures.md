# SonarQube: Get Component Measures

Retrieves component measures from SonarQube.

```
POST https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/get-component-measures/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SonarQube `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/get-component-measures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "component": "string",
    "metricKeys": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonarQube/actions/get-component-measures/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "component": "string",
      "metricKeys": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `component` | string | yes | Component key. Required by /api/measures/component. |
| `metricKeys` | string | yes | Comma-separated metric keys. Required by /api/measures/component. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "component": {},
      "metrics": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `component` | object |  |
| `metrics` | array<object> |  |

## Native endpoint

Through the native SonarQube API, this operation is `GET /api/measures/component` (base URL `https://sonarcloud.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-component-measures.md) for the provider-specific parameters and requirements.

