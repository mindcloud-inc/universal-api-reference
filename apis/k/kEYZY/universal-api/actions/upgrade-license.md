# KEYZY: Upgrade License

Upgrades a KEYZY license from another license.

```
POST https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/upgrade-license/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KEYZY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/upgrade-license/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "currentSerial": "string",
    "upgradeSerial": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kEYZY/actions/upgrade-license/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "currentSerial": "string",
      "upgradeSerial": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currentSerial` | string | yes | Current license serial number. |
| `upgradeSerial` | string | yes | Upgrade license serial number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Upgrade confirmation message. |

## Native endpoint

Through the native KEYZY API, this operation is `POST /licenses/upgrade` (base URL `https://api.keyzy.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upgrade-license.md) for the provider-specific parameters and requirements.

