# Cloudmersive Data Validation: Validate Postal Code

Validates a postal code with Cloudmersive Data Validation.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-postal-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudmersive Data Validation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-postal-code/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveDataValidation/actions/validate-postal-code/run', {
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
| `input` | object | yes | Postal code validation request object containing postal code and country details. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "City": "string",
      "Latitude": 1,
      "Longitude": 1,
      "StateOrProvince": "string",
      "ValidPostalCode": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `City` | string |  |
| `Latitude` | number |  |
| `Longitude` | number |  |
| `StateOrProvince` | string |  |
| `ValidPostalCode` | boolean |  |

## Native endpoint

Through the native Cloudmersive Data Validation API, this operation is `POST /validate/address/postal-code` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-postal-code.md) for the provider-specific parameters and requirements.

