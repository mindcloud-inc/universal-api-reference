# 4HSE: Create Demand

Creates a new demand in 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/create-demand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/create-demand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actionId": "string",
    "actionType": "string",
    "resourceId": "string",
    "resourceType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/create-demand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actionId": "string",
      "actionType": "string",
      "resourceId": "string",
      "resourceType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actionId` | string | yes | Action ID. |
| `actionType` | string | yes | Action type. |
| `resourceId` | string | yes | Resource ID. |
| `resourceType` | string | yes | Resource type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native 4HSE API returns.

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/demand/create` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-demand.md) for the provider-specific parameters and requirements.

