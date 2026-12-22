# Cypress: Cypress Test Types

Retrieves Cypress test type adoption data from Cypress Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cypress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-types/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "day": "string",
      "testingType": "string",
      "totalCt": 1,
      "totalE2e": 1,
      "totalTests": 1,
      "week": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `day` | string | Day bucket returned by Cypress when applicable. |
| `testingType` | string | Cypress testing type such as e2e or component. |
| `totalCt` | number | Total component tests counted in the report row. |
| `totalE2e` | number | Total end-to-end tests counted in the report row. |
| `totalTests` | number | Total tests counted in the report row. |
| `week` | string | Week bucket returned by Cypress when applicable. |

## Native endpoint

Through the native Cypress API, this operation is `GET /` (base URL `https://cloud.cypress.io/enterprise-reporting/report`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cypress-test-types.md) for the provider-specific parameters and requirements.

