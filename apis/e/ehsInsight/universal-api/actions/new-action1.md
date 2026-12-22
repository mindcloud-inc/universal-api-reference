# EHS Insight: Get Entity Schema



```
POST https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/new-action1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EHS Insight `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/new-action1/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/new-action1/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityName` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resultCode": "string",
      "rowUID": "string",
      "entityName": "Ava Chen",
      "changeToken": "string",
      "schema": {
        "fields": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resultCode` | string |  |
| `rowUID` | string |  |
| `entityName` | string |  |
| `changeToken` | string |  |
| `schema` | object |  |
| `schema.fields` | array<object> |  |

## Native endpoint

Through the native EHS Insight API, this operation is `GET /v4/entity/:entityName/schema` (base URL `https://{{credentials.companyName}}.ehsinsight.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/new-action1.md) for the provider-specific parameters and requirements.

