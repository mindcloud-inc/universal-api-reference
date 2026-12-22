# Court Drive: Validate PACER Credentials



```
POST https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/validate-pacer-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Court Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/validate-pacer-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/validate-pacer-credentials/run', {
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
      "client_code_format": "string",
      "client_code_message": "string",
      "error_message": "string",
      "has_e_filer_privileges": true,
      "is_client_code_required": true,
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client_code_format` | string |  |
| `client_code_message` | string |  |
| `error_message` | string |  |
| `has_e_filer_privileges` | boolean |  |
| `is_client_code_required` | boolean |  |
| `valid` | boolean |  |

## Native endpoint

Through the native Court Drive API, this operation is `POST /pacer/credentials/validate` (base URL `https://v1.courtapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-pacer-credentials.md) for the provider-specific parameters and requirements.

