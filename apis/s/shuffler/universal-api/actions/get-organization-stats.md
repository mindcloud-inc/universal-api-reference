# Shuffler: Get Organization Stats

Retrieves organization stats from Shuffler.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-organization-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-organization-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/get-organization-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Org Id path parameter. |
| `top` | string | no | Optional top limit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyAppExecutions": 1,
      "orgId": "string",
      "orgName": "Ava Chen",
      "totalAppExecutions": 1,
      "totalWorkflowExecutions": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyAppExecutions` | number |  |
| `orgId` | string |  |
| `orgName` | string |  |
| `totalAppExecutions` | number |  |
| `totalWorkflowExecutions` | number |  |

## Native endpoint

Through the native Shuffler API, this operation is `GET /orgs/{orgId}/stats` (base URL `https://shuffler.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-stats.md) for the provider-specific parameters and requirements.

