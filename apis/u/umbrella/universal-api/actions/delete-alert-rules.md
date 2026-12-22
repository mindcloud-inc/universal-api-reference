# Umbrella: Delete Alert Rules

Deletes existing alert rules from Umbrella.

```
POST https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/delete-alert-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umbrella `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/delete-alert-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ruleIds": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/delete-alert-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ruleIds": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ruleIds` | list<number> | yes | A list of alert rule IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorIds": [
        1
      ],
      "success": true,
      "successfulIds": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorIds` | array<number> |  |
| `success` | boolean |  |
| `successfulIds` | array<number> |  |

## Native endpoint

Through the native Umbrella API, this operation is `DELETE https://api.sse.cisco.com/admin/v2/alerting/rules` (base URL `https://api.umbrella.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-alert-rules.md) for the provider-specific parameters and requirements.

