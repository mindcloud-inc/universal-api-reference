# Rithum DSCO: Get Invoice

Retrieves an invoice from Rithum DSCO.

```
POST https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-invoice-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum DSCO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-invoice-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumDSCOV2/actions/get-invoice-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Required identifier key used to find the invoice. |
| `value` | string | yes | Required identifier value used to find the invoice. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "invoiceId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invoiceId` | string | Invoice identifier. |
| `status` | string | Invoice status. |

## Native endpoint

Through the native Rithum DSCO API, this operation is `GET invoice` (base URL `https://api.dsco.io/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice-by-id.md) for the provider-specific parameters and requirements.

