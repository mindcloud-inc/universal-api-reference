# ClearoutPhone: Get Bulk Phone Number Validation Progress Status

Retrieves the progress status of a bulk validation job in ClearoutPhone.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-bulk-phone-number-validation-progress-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClearoutPhone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-bulk-phone-number-validation-progress-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "5cc81d0589c374444f03a5a4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-bulk-phone-number-validation-progress-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "5cc81d0589c374444f03a5a4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Bulk validation list identifier Example: `5cc81d0589c374444f03a5a4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "percentile": 1,
      "progressStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `percentile` | number |  |
| `progressStatus` | string |  |

## Native endpoint

Through the native ClearoutPhone API, this operation is `GET /phonenumber/bulk/progress_status` (base URL `https://api.clearoutphone.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-phone-number-validation-progress-status.md) for the provider-specific parameters and requirements.

