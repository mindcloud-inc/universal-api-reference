# GMass: Remove Unsubscribed Domain

Deletes an unsubscribed domain from GMass.

```
POST https://connect.mindcloud.co/v2/universal/apps/gMass/actions/remove-unsubscribed-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GMass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gMass/actions/remove-unsubscribed-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "codex-stage3.invalid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gMass/actions/remove-unsubscribed-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "codex-stage3.invalid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to remove from the account unsubscribe domain list. Example: `codex-stage3.invalid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "unsubscribeTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string | Domain removed from the account unsubscribe domain list. |
| `unsubscribeTime` | date | Time on the unsubscribe domain record returned by GMass. |

## Native endpoint

Through the native GMass API, this operation is `DELETE /unsubscribes/domain/:domain` (base URL `https://api.gmass.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-unsubscribed-domain.md) for the provider-specific parameters and requirements.

