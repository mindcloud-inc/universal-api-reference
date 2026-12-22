# Cloudmersive Data Validation: Parse Full Name

Parses a full name with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/parse-full-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/parse-full-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/parse-full-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input` | object | yes | Full-name parse and validation request object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DisplayName": "Ava Chen",
      "FirstName": "Ava",
      "LastName": "Chen",
      "MiddleName": "Ava Chen",
      "NickName": "Ava Chen",
      "Successful": true,
      "Suffix": "string",
      "Title": "string",
      "ValidationResult_FirstName": "Ava",
      "ValidationResult_LastName": "Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DisplayName` | string |  |
| `FirstName` | string |  |
| `LastName` | string |  |
| `MiddleName` | string |  |
| `NickName` | string |  |
| `Successful` | boolean |  |
| `Suffix` | string |  |
| `Title` | string |  |
| `ValidationResult_FirstName` | string |  |
| `ValidationResult_LastName` | string |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/name/full-name` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-full-name.md) for the provider-specific parameters and requirements.

