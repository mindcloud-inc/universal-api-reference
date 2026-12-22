# Currents: Get Project Insights



```
POST https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-project-insights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-project-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateEnd": "string",
    "dateStart": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-project-insights/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateEnd": "string",
      "dateStart": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateEnd` | string | yes | End date for filtering the query results |
| `dateStart` | string | yes | Start date for filtering the query results |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "dateEnd": "string",
        "dateStart": "string",
        "orgId": "string",
        "projectId": "string",
        "results": {}
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.dateEnd` | string |  |
| `data.dateStart` | string |  |
| `data.orgId` | string |  |
| `data.projectId` | string |  |
| `data.results` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Currents API, this operation is `GET /projects/:projectId/insights` (base URL `https://api.currents.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-insights.md) for the provider-specific parameters and requirements.

