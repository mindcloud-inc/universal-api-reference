# CallScaler: Search Available Numbers

Finds available numbers in CallScaler.

```
POST https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/search-available-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallScaler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/search-available-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "areaCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callScaler/actions/search-available-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "areaCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `areaCode` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capabilities": {
        "mms": true,
        "sms": true,
        "voice": true
      },
      "friendly_name": "Ava Chen",
      "iso_country": "string",
      "number_type": "string",
      "phone_number": "string",
      "region": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capabilities.mms` | boolean | Whether MMS is supported. |
| `capabilities.sms` | boolean | Whether SMS is supported. |
| `capabilities.voice` | boolean | Whether voice is supported. |
| `friendly_name` | string | Formatted display name for the available number. |
| `iso_country` | string | ISO country code for the available number. |
| `number_type` | string | Available number type. |
| `phone_number` | string | Available phone number. |
| `region` | string | Region for the available number. |

## Native endpoint

Through the native CallScaler API, this operation is `POST /numbers/search` (base URL `https://callscaler.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-available-numbers.md) for the provider-specific parameters and requirements.

