# SpreadsheetWeb Hub: Calculate Multiple

Performs multiple calculations in SpreadsheetWeb Hub.

```
POST https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/calculate-multiple/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SpreadsheetWeb Hub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/calculate-multiple/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request.applicationId": "string",
    "request.workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/spreadsheetWebHub/actions/calculate-multiple/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "request.applicationId": "string",
      "request.workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request.applicationId` | string | yes | SpreadsheetWeb application identifier for the bulk calculation request. |
| `request.workspaceId` | string | yes | Workspace identifier for the bulk calculation request. |
| `request.inputs` | object | no | Dictionary of calculation inputs keyed by request item identifier. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SpreadsheetWeb Hub API returns.

## Native endpoint

Through the native SpreadsheetWeb Hub API, this operation is `POST /calculations/calculatemultiple` (base URL `https://api.spreadsheetweb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-multiple.md) for the provider-specific parameters and requirements.

