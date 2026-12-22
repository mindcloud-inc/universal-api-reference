# Kite Suite: Get communications of a specific thread.



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-communications-of-a-specific-thread/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-communications-of-a-specific-thread/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-communications-of-a-specific-thread/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | thread ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "accountID": {},
      "communicationID": {},
      "createdBy": "string",
      "itemID": {},
      "sentAt": "string",
      "status": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `accountID` | object |  |
| `communicationID` | object |  |
| `createdBy` | string |  |
| `itemID` | object |  |
| `sentAt` | string |  |
| `status` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/communication/email/thread/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-communications-of-a-specific-thread.md) for the provider-specific parameters and requirements.

