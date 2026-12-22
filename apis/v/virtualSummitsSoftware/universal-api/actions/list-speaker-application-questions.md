# Virtual Summits Software: List Speaker Application Questions



```
POST https://connect.mindcloud.co/v2/universal/apps/virtualSummitsSoftware/actions/list-speaker-application-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Virtual Summits Software `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtualSummitsSoftware/actions/list-speaker-application-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "summitId": "4463"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/virtualSummitsSoftware/actions/list-speaker-application-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "summitId": "4463"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `summitId` | number | yes | Example: `4463`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Virtual Summits Software API returns.

## Native endpoint

Through the native Virtual Summits Software API, this operation is `GET /summits/:summitId/speaker-application-questions` (base URL `https://api.virtualsummits.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-speaker-application-questions.md) for the provider-specific parameters and requirements.

