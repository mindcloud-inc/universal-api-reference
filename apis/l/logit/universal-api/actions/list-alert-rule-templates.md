# Logit: List Alert Rule Templates

Retrieves alert rule templates from Logit.

```
POST https://connect.mindcloud.co/v2/universal/apps/logit/actions/list-alert-rule-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logit/actions/list-alert-rule-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logit/actions/list-alert-rule-templates/run', {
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
      "templates": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `templates` | array<string> |  |

## Native endpoint

Through the native Logit API, this operation is `GET /api/alert-rule-templates` (base URL `https://dashboard.logit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alert-rule-templates.md) for the provider-specific parameters and requirements.

