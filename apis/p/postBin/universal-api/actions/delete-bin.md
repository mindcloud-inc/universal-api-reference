# PostBin: Delete Bin

Deletes a PostBin bin and its requests.

```
POST https://connect.mindcloud.co/v2/universal/apps/postBin/actions/delete-bin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostBin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postBin/actions/delete-bin/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postBin/actions/delete-bin/run', {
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
      "msg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `msg` | string | Deletion status message. |

## Native endpoint

Through the native PostBin API, this operation is `DELETE /bin/:binId` (base URL `https://www.postb.in/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-bin.md) for the provider-specific parameters and requirements.

