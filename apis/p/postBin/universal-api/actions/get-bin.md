# PostBin: Get Bin

Retrieves a PostBin bin by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/postBin/actions/get-bin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostBin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postBin/actions/get-bin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "binId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postBin/actions/get-bin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "binId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `binId` | string | yes | The PostBin bin identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "binId": "string",
      "expires": 1,
      "now": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `binId` | string | Opaque identifier for the temporary bin. |
| `expires` | number | UTC timestamp in milliseconds when the bin expires. |
| `now` | number | UTC timestamp in milliseconds when the bin was created. |

## Native endpoint

Through the native PostBin API, this operation is `GET /bin/:binId` (base URL `https://www.postb.in/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bin.md) for the provider-specific parameters and requirements.

