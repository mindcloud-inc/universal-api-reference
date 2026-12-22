# Court Drive: Check PACER Account Filer Status



```
POST https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/check-pacer-account-filer-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Court Drive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/check-pacer-account-filer-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pacerUser": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/courtDrive/actions/check-pacer-account-filer-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pacerUser": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pacerUser` | string | yes | PACER username to check filer status for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error_description": "string",
      "has_e_filer_privileges": true,
      "is_training": true,
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error_description` | string |  |
| `has_e_filer_privileges` | boolean |  |
| `is_training` | boolean |  |
| `valid` | boolean |  |

## Native endpoint

Through the native Court Drive API, this operation is `POST /pacer/credentials/check-filer-status` (base URL `https://v1.courtapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-pacer-account-filer-status.md) for the provider-specific parameters and requirements.

