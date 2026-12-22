# Klipfolio: Get Klip Share Rights

Retrieves share rights for a Klip in Klipfolio.

```
POST https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip-share-rights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Klipfolio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip-share-rights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/klipfolio/actions/get-klip-share-rights/run', {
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
| `klipId` | string | no | The Klipfolio klip ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "share_rights": [
        {}
      ],
      "user_share_rights": [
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
| `share_rights` | array<object> |  |
| `user_share_rights` | array<object> |  |

## Native endpoint

Through the native Klipfolio API, this operation is `GET /klips/:klipId/share-rights` (base URL `https://app.klipfolio.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-klip-share-rights.md) for the provider-specific parameters and requirements.

