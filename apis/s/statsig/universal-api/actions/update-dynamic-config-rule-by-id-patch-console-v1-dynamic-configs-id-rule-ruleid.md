# Statsig: Update Dynamic Config Rule By Id

Updates a dynamic config rule in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-dynamic-config-rule-by-id-patch-console-v1-dynamic-configs-id-rule-ruleid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-dynamic-config-rule-by-id-patch-console-v1-dynamic-configs-id-rule-ruleid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "ruleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-dynamic-config-rule-by-id-patch-console-v1-dynamic-configs-id-rule-ruleid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "ruleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Dynamic Config ID |
| `ruleId` | string | yes | Rule ID |
| `name` | string | no | Request body field. |
| `passPercentage` | number | no | Request body field. |
| `conditions` | list | no | Request body field. |
| `environments` | list | no | Request body field. |
| `baseID` | string | no | Request body field. |
| `returnValue` | object | no | Request body field. |
| `completedAutomatedRollouts` | list | no | Request body field. |
| `pendingAutomatedRollouts` | list | no | Request body field. |
| `returnValueJson5` | string | no | Request body field. |
| `variants` | list | no | Request body field. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dryRun` | boolean | no | Skips persisting updates to the entity (used to validate that inputs are correct) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `PATCH /console/v1/dynamic_configs/{id}/rule/{ruleId}` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-dynamic-config-rule-by-id-patch-console-v1-dynamic-configs-id-rule-ruleid.md) for the provider-specific parameters and requirements.

