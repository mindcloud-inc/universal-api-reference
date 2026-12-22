# GetSales.io: Cancel Contact From All Automations



```
POST https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/cancel-contact-from-all-automations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GetSales.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/cancel-contact-from-all-automations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/cancel-contact-from-all-automations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadUuid` | string | yes | UUID of the contact to cancel from all active automations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |

## Native endpoint

Through the native GetSales.io API, this operation is `PUT /flows/api/flows/leads/{leadUuid}/cancel-all` (base URL `https://amazing.getsales.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-contact-from-all-automations.md) for the provider-specific parameters and requirements.

