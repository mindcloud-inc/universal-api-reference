# PubNub: List Secret Keys For Keyset

Retrieves secret keys for a PubNub keyset.

```
POST https://connect.mindcloud.co/v2/universal/apps/pubNub/actions/list-secret-keys-for-keyset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PubNub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pubNub/actions/list-secret-keys-for-keyset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keysetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pubNub/actions/list-secret-keys-for-keyset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keysetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keysetId` | string | yes | The PubNub keyset ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "secretKeys": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `secretKeys` | array<object> | The secret keys for the keyset. |

## Native endpoint

Through the native PubNub API, this operation is `GET /keysets/:keysetId/secret-keys` (base URL `https://admin-api.pubnub.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-secret-keys-for-keyset.md) for the provider-specific parameters and requirements.

