# SIGNL4: List Team Event Sources

Retrieves event sources for a team from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-event-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-event-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "sample-team-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-team-event-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "sample-team-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | SIGNL4 team ID. Example: `sample-team-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "https://example.com",
      "description": "string",
      "disabled": true,
      "groupId": "string",
      "id": "string",
      "name": "Ava Chen",
      "options": 1,
      "subscriptionId": "string",
      "teamId": "string",
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `description` | string |  |
| `disabled` | boolean |  |
| `groupId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `options` | number |  |
| `subscriptionId` | string |  |
| `teamId` | string |  |
| `type` | number |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/teams/{teamId}/eventSources` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-team-event-sources.md) for the provider-specific parameters and requirements.

