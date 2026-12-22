# Flow Blockchain: Get Blocks by Height

Retrieves blocks from Flow Blockchain by height.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-blocks-by-height/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow Blockchain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-blocks-by-height/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/get-blocks-by-height/run', {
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
| `height` | string | no | Block height or height alias to fetch. Incompatible with start and end height. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_expandable": {},
      "_links": {},
      "block_status": "string",
      "header": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_expandable` | object | Expandable Flow API resource links. |
| `_links` | object | Flow API resource links. |
| `block_status` | string | Flow block status. |
| `header` | object | Block header metadata. |

## Native endpoint

Through the native Flow Blockchain API, this operation is `GET /blocks` (base URL `https://rest-mainnet.onflow.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-blocks-by-height.md) for the provider-specific parameters and requirements.

