# Imagior: Retrieve Account Details

Retrieves account details from Imagior.

```
POST https://connect.mindcloud.co/v2/universal/apps/imagior/actions/retrieve-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Imagior `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imagior/actions/retrieve-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imagior/actions/retrieve-account-details/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "requestCompletionTime": "string",
      "status": "string",
      "statusCode": 1,
      "timestamp": "2026-05-07T12:00:00.000Z",
      "usage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `requestCompletionTime` | string | Time it took to complete the request. |
| `status` | string | Indicates whether the request was successful. |
| `statusCode` | number | HTTP-style success code returned by Imagior. |
| `timestamp` | date | When the request completed. |
| `usage` | object | Remaining credit information. |

## Native endpoint

Through the native Imagior API, this operation is `GET /user/account` (base URL `https://api.imagior.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-account-details.md) for the provider-specific parameters and requirements.

