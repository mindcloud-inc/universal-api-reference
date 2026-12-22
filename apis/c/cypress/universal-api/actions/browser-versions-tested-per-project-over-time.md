# Cypress: Browser Versions Tested Per Project Over Time

Retrieves project-level browser versions over time from Cypress Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/cypress/actions/browser-versions-tested-per-project-over-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cypress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cypress/actions/browser-versions-tested-per-project-over-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cypress/actions/browser-versions-tested-per-project-over-time/run', {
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
      "browser": "string",
      "day": "string",
      "projectName": "Ava Chen",
      "specCount": 1,
      "version": "string",
      "week": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser` | string | Browser name returned by Cypress. |
| `day` | string | Day bucket returned by Cypress. |
| `projectName` | string | Cypress project name returned by the report. |
| `specCount` | number | Number of specs counted for the browser version. |
| `version` | string | Browser version returned by Cypress. |
| `week` | string | Week bucket returned by Cypress. |

## Native endpoint

Through the native Cypress API, this operation is `GET /` (base URL `https://cloud.cypress.io/enterprise-reporting/report`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/browser-versions-tested-per-project-over-time.md) for the provider-specific parameters and requirements.

