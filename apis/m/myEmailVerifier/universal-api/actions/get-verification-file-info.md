# MyEmailVerifier: Get Verification File Info

Retrieves bulk verification job details from MyEmailVerifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-verification-file-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyEmailVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-verification-file-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "257866"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-verification-file-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "257866"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | number | yes | Bulk verification file ID returned by Upload Verification File. Example: `257866`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": {},
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | object | Bulk verification job details, counts, and report URLs. |
| `status` | boolean | Whether the file info request succeeded. |

## Native endpoint

Through the native MyEmailVerifier API, this operation is `GET /verifier/file_info/{{credentials.apiKey}}/:fileId` (base URL `https://client.myemailverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-verification-file-info.md) for the provider-specific parameters and requirements.

