# Cutt.ly: Set Click Expiration

Sets click-based expiration for a shortened link in Cutt.ly.

```
POST https://connect.mindcloud.co/v2/universal/apps/cuttly/actions/set-click-expiration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cutt.ly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cuttly/actions/set-click-expiration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "edit": "string",
    "expireCond": 1,
    "expireRedirect": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cuttly/actions/set-click-expiration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "edit": "string",
      "expireCond": 1,
      "expireRedirect": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `edit` | string | yes | The short link to edit. |
| `expireCond` | number | yes | Number of clicks before expiration triggers. |
| `expireRedirect` | string | yes | Destination URL after the click threshold is reached. |
| `expireUnique` | number | no | Set to 1 to count only unique clicks, or 0 for all clicks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | number | Provider status code for the operation. |

## Native endpoint

Through the native Cutt.ly API, this operation is `GET /api.php` (base URL `https://cutt.ly/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-click-expiration.md) for the provider-specific parameters and requirements.

