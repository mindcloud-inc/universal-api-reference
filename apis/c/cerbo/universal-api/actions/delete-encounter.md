# Cerbo: Delete Encounter

Deletes an existing encounter from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-encounter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-encounter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "encounter_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/delete-encounter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "encounter_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `encounter_id` | number | yes | Encounter identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "data": "string",
      "id": 1,
      "message": "string",
      "object": "string",
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `data` | string |  |
| `id` | number |  |
| `message` | string |  |
| `object` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Cerbo API, this operation is `DELETE /encounters/:encounter_id` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-encounter.md) for the provider-specific parameters and requirements.

