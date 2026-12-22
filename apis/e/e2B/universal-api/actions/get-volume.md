# E2B: Get Volume

Retrieves a team volume from E2B.

```
POST https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-volume/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a E2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-volume/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "volumeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-volume/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "volumeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `volumeId` | string | yes | Identifier of the volume. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "token": "string",
      "volumeID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Name of the volume. |
| `token` | string | Auth token for interacting with volume content. |
| `volumeID` | string | ID of the volume. |

## Native endpoint

Through the native E2B API, this operation is `GET /volumes/{volumeID}` (base URL `https://api.e2b.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-volume.md) for the provider-specific parameters and requirements.

