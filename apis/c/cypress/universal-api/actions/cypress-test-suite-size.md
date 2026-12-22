# Cypress: Cypress Test Suite Size

Retrieves Cypress test suite size data from Cypress Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-suite-size/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cypress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-suite-size/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cypress/actions/cypress-test-suite-size/run', {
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
| `totalCt` | number | Average component tests returned by Cypress for the period. |
| `totalE2e` | number | Average end-to-end tests returned by Cypress for the period. |
| `totalTests` | number | Average total tests returned by Cypress for the period. |
| `week` | string | Week bucket returned by Cypress. |

## Native endpoint

Through the native Cypress API, this operation is `GET /` (base URL `https://cloud.cypress.io/enterprise-reporting/report`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cypress-test-suite-size.md) for the provider-specific parameters and requirements.

