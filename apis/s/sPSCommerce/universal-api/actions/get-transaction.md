# SPS Commerce: Get Transaction

Retrieve a specific file.

```
POST https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SPS Commerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filePath": "testout/fileName.dat"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filePath": "testout/fileName.dat"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filePath` | string | yes | Full absolute path to the file (case sensitive). Example: `testout/fileName.dat`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SPS Commerce API returns.

## Native endpoint

Through the native SPS Commerce API, this operation is `GET transactions/v5/data/:filePath` (base URL `https://api.spscommerce.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction.md) for the provider-specific parameters and requirements.

