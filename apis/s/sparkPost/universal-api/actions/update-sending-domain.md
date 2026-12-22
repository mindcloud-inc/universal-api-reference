# SparkPost: Update Sending Domain



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/update-sending-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/update-sending-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "mail-codex-stage3-20260324.net"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/update-sending-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "mail-codex-stage3-20260324.net"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Sending domain to update. Default: `mail-codex-stage3-20260324.net`. |
| `isDefaultBounceDomain` | boolean | no | Whether this domain becomes the default bounce domain. |
| `sharedWithSubaccounts` | boolean | no | Whether the sending domain can be shared with subaccounts. |
| `trackingDomain` | string | no | Associated tracking domain. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `message` | string |  |

## Native endpoint

Through the native SparkPost API, this operation is `PUT /sending-domains/:domain` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sending-domain.md) for the provider-specific parameters and requirements.

