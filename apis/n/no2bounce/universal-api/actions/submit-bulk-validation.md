# no2bounce: Submit Bulk Validation

Creates a bulk validation job in no2bounce.

```
POST https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/submit-bulk-validation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a no2bounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/submit-bulk-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailList[]": "Add one or more email addresses"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/submit-bulk-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailList[]": "Add one or more email addresses"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailList[]` | array<string> | yes | Provide one or more email addresses to validate. Example: `Add one or more email addresses`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "trackingId": "string"
      },
      "message": "string",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.trackingId` | string |  |
| `message` | string |  |
| `statusCode` | number |  |

## Native endpoint

Through the native no2bounce API, this operation is `POST /n2b_validate_bulk` (base URL `https://connect.no2bounce.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-bulk-validation.md) for the provider-specific parameters and requirements.

