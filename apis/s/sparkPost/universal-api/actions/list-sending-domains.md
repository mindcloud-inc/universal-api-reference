# SparkPost: List Sending Domains



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-sending-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-sending-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-sending-domains/run', {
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
| `ownershipVerified` | boolean | no | Filter by verified ownership status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationTime": "string",
      "domain": "string",
      "isDefaultBounceDomain": true,
      "sharedWithSubaccounts": true,
      "status": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationTime` | string |  |
| `domain` | string |  |
| `isDefaultBounceDomain` | boolean |  |
| `sharedWithSubaccounts` | boolean |  |
| `status` | object |  |

## Native endpoint

Through the native SparkPost API, this operation is `GET /sending-domains` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sending-domains.md) for the provider-specific parameters and requirements.

