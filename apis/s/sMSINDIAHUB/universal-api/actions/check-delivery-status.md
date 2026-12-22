# SMSINDIAHUB: Check Delivery Status

Retrieves SMS delivery status from SMSINDIAHUB by message ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-delivery-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSINDIAHUB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-delivery-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-delivery-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageid` | string | yes | The message ID returned by SMSINDIAHUB when the SMS was submitted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DoneDate": "string",
      "MobileNumber": "string",
      "Status": "string",
      "SubmitDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DoneDate` | string | Final delivery timestamp. |
| `MobileNumber` | string | Recipient mobile number. |
| `Status` | string | Delivery status. |
| `SubmitDate` | string | Submission timestamp. |

## Native endpoint

Through the native SMSINDIAHUB API, this operation is `GET /vendorsms/checkdelivery.aspx` (base URL `https://cloud.smsindiahub.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-delivery-status.md) for the provider-specific parameters and requirements.

