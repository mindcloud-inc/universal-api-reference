# Infobip: Get Scheduled Email Statuses



```
POST https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-scheduled-email-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infobip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-scheduled-email-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infobip/actions/get-scheduled-email-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkId` | string | yes | The ID that uniquely identifies the sent bulk. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bulks": {
        "bulkId": "string",
        "status": "string"
      },
      "externalBulkId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bulks` | array<object> |  |
| `bulks.bulkId` | string |  |
| `bulks.status` | string |  |
| `externalBulkId` | string |  |

## Native endpoint

Through the native Infobip API, this operation is `GET /email/1/bulks/status` (base URL `https://rkpzwe.api.infobip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scheduled-email-statuses.md) for the provider-specific parameters and requirements.

