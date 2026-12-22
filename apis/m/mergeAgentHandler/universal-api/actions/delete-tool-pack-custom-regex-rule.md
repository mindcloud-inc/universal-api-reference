# Merge Agent Handler: Delete Tool Pack Custom Regex Rule

Deletes a tool pack custom regex rule from Merge Agent Handler.

```
POST https://connect.mindcloud.co/v2/universal/apps/mergeAgentHandler/actions/delete-tool-pack-custom-regex-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merge Agent Handler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mergeAgentHandler/actions/delete-tool-pack-custom-regex-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mergeAgentHandler/actions/delete-tool-pack-custom-regex-rule/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ruleId` | string | no | ID of the custom regex rule. |
| `toolPackId` | string | no | ID of the tool pack. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Merge Agent Handler API returns.

## Native endpoint

Through the native Merge Agent Handler API, this operation is `DELETE /tool-packs/:tool_pack_id/custom-regex-rules/:rule_id/` (base URL `https://ah-api.merge.dev/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-tool-pack-custom-regex-rule.md) for the provider-specific parameters and requirements.

