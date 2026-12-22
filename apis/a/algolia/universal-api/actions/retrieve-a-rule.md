# Algolia: Retrieve a Rule

Retrieves an existing rule from Algolia.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen",
    "objectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-a-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen",
      "objectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | Name of the index on which to retrieve the rule. |
| `objectId` | string | yes | Unique identifier of the rule object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conditions": [
        {}
      ],
      "consequence": {},
      "description": "string",
      "enabled": true,
      "objectID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conditions` | array<object> |  |
| `consequence` | object |  |
| `description` | string |  |
| `enabled` | boolean |  |
| `objectID` | string |  |

## Native endpoint

Through the native Algolia API, this operation is `GET /1/indexes/:indexName/rules/:objectID` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-a-rule.md) for the provider-specific parameters and requirements.

