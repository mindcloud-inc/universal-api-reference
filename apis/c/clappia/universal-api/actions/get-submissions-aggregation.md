# Clappia: Get Submissions Aggregation

Retrieves submission aggregation results from Clappia.

```
POST https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submissions-aggregation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clappia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submissions-aggregation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "requestingUserEmailAddress": "ava@example.com",
    "aggregationDimensions[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-submissions-aggregation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "requestingUserEmailAddress": "ava@example.com",
      "aggregationDimensions[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clappia app ID. |
| `requestingUserEmailAddress` | string | yes | Email address of the Clappia user on whose behalf aggregation should run. |
| `aggregationDimensions[]` | array<object> | yes | Array of aggregation dimension objects describing the metrics to calculate. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dimensions[]` | array<object> | no | Optional array of dimension objects for grouping aggregation results. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Clappia API returns.

## Native endpoint

Through the native Clappia API, this operation is `POST /submissions/getSubmissionsAggregation` (base URL `https://api-public-v4.clappia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submissions-aggregation.md) for the provider-specific parameters and requirements.

