# Magileads: Get Blacklist

Retrieves a blacklist profile from Magileads.

```
POST https://connect.mindcloud.co/v2/universal/apps/magileads/actions/get-blacklist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Magileads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/magileads/actions/get-blacklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blacklist_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/magileads/actions/get-blacklist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blacklist_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `blacklist_id` | number | yes | The blacklist ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blacklist_profile": {},
      "state": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blacklist_profile` | object |  |
| `state` | boolean |  |

## Native endpoint

Through the native Magileads API, this operation is `GET /blacklists/:blacklist_id` (base URL `https://app.api-magileads.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-blacklist.md) for the provider-specific parameters and requirements.

