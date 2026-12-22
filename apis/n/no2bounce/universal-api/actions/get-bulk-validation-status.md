# no2bounce: Get Bulk Validation Status

Retrieves bulk validation status from no2bounce by tracking ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/get-bulk-validation-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a no2bounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/get-bulk-validation-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "Paste the tracking ID"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/no2bounce/actions/get-bulk-validation-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "Paste the tracking ID"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | Use the tracking ID returned by Submit Bulk Validation. Example: `Paste the tracking ID`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditDebited": 1,
      "overallStatus": "string",
      "percent": 1,
      "result": {
        "downloadFile": "string"
      },
      "totalCredit": 1,
      "totalRecord": 1,
      "trackingId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditDebited` | number |  |
| `overallStatus` | string |  |
| `percent` | number |  |
| `result.downloadFile` | string |  |
| `totalCredit` | number |  |
| `totalRecord` | number |  |
| `trackingId` | string |  |

## Native endpoint

Through the native no2bounce API, this operation is `GET /n2b_validate_bulk` (base URL `https://connect.no2bounce.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-validation-status.md) for the provider-specific parameters and requirements.

