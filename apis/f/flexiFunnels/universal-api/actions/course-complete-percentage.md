# FlexiFunnels: Course Complete Percentage

Retrieves course completion percentages from FlexiFunnels.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/course-complete-percentage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FlexiFunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/course-complete-percentage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "funnelPageId": "1027516",
    "courseId": "91090",
    "lessonId": "545366"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexiFunnels/actions/course-complete-percentage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "funnelPageId": "1027516",
      "courseId": "91090",
      "lessonId": "545366"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `funnelPageId` | number | yes | Default: `1027516`. |
| `courseId` | number | yes | Default: `91090`. |
| `lessonId` | number | yes | Default: `545366`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native FlexiFunnels API returns.

## Native endpoint

Through the native FlexiFunnels API, this operation is `POST /api/completeperc` (base URL `https://bridge.flexifunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/course-complete-percentage.md) for the provider-specific parameters and requirements.

