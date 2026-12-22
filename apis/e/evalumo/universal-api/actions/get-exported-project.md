# Evalumo: Get Exported Project

Finds an exported project in Evalumo by ID or name.

```
POST https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/get-exported-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evalumo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/get-exported-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lookup": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/get-exported-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lookup": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lookup` | string | yes | Exported project id, original project id, or project name lookup value. |
| `lineItemsToExpand` | string | no | Optional comma-separated line item sections to expand in the response. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Evalumo API returns.

## Native endpoint

Through the native Evalumo API, this operation is `GET /exportedProject/:lookup` (base URL `https://api.evalumo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-exported-project.md) for the provider-specific parameters and requirements.

