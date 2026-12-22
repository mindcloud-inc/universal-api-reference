# Lakera AI Guardrails Universal API Examples

These examples use the MindCloud API key and Lakera AI Guardrails connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Policy Health



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/check-policy-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lakeraAIGuardrails/actions/check-policy-health/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "isDefault": true,
      "lint": {
        "errors": [
          {}
        ],
        "passed": true
      },
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Policy Health action reference](actions/check-policy-health.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lakeraAIGuardrails/latest/actions/check-policy-health).
