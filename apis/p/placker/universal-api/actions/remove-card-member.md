# Placker: Remove Card Member



```
POST https://connect.mindcloud.co/v2/universal/apps/placker/actions/remove-card-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Placker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placker/actions/remove-card-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "card": "12345",
    "member": "987"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placker/actions/remove-card-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "card": "12345",
      "member": "987"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `card` | number | yes | Card ID. Example: `12345`. |
| `member` | number | yes | Member ID. Example: `987`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Placker API returns.

## Native endpoint

Through the native Placker API, this operation is `DELETE /card/:card/member/:member` (base URL `https://api.placker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-card-member.md) for the provider-specific parameters and requirements.

