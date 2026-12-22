# Agile CRM: Update Deal

Updates an existing deal in Agile CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/update-deal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agile CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/update-deal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "6608781712228352"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/update-deal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "6608781712228352"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | list | yes | Example: `6608781712228352`. |
| `name` | string | no | Example: `Deal Test`. |
| `expectedValue` | number | no | Example: `1000`. |
| `milestone` | string | no | Example: `Prospect`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agile CRM API returns.

## Native endpoint

Through the native Agile CRM API, this operation is `PUT /opportunity/partial-update` (base URL `https://mindcloud.agilecrm.com/dev/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-deal.md) for the provider-specific parameters and requirements.

