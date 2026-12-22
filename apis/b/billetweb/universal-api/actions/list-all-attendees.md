# Billetweb: List All Attendees

Retrieves attendees across all Billetweb events.

```
POST https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-all-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billetweb `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-all-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-all-attendees/run', {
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
| `lastUpdate` | number | no | Only return attendees updated after this Unix timestamp. |
| `since` | number | no | Only return attendees updated during the last N minutes. |
| `to` | number | no | Only return attendees modified before this Unix timestamp. |
| `tag` | string | no | Filter attendees for events containing a specific tag. |
| `futur` | boolean | no | Only include unfinished events. |
| `email` | string | no | Filter by buyer email. |
| `ticket` | number | no | Filter by ticket identifier. |
| `session` | string | no | Filter by session identifier. |
| `used` | number | no | Filter by check-in state. |
| `disabled` | number | no | Include refunded or canceled tickets. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billetweb API returns.

## Native endpoint

Through the native Billetweb API, this operation is `GET /attendees` (base URL `https://www.billetweb.fr/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-attendees.md) for the provider-specific parameters and requirements.

