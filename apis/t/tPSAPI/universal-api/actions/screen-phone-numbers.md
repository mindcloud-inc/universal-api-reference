# TPS API: Screen Phone Numbers

Screens phone numbers against TPS and CTPS lists in TPS API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tPSAPI/actions/screen-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TPS API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tPSAPI/actions/screen-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumbers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tPSAPI/actions/screen-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumbers": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumbers` | list<string> | yes | Phone numbers to screen against the selected TPS lists. |
| `checkTps` | boolean | no | Screen numbers against the TPS list. Default: `true`. |
| `checkCtps` | boolean | no | Screen numbers against the CTPS list. Default: `false`. |
| `returnCallableNumbersOnly` | boolean | no | Return only numbers that are not on the selected list or lists. Default: `false`. |
| `returnPrettierNumbers` | boolean | no | Include a prettier phone number field in the response. Default: `false`. |
| `returnDateAdded` | boolean | no | Include the date each number was added to the selected list or lists. Default: `false`. |
| `noLogging` | boolean | no | Prevent the provider from storing full numbers in logs. Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TPS API API returns.

## Native endpoint

Through the native TPS API API, this operation is `POST /` (base URL `https://service.tpsapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/screen-phone-numbers.md) for the provider-specific parameters and requirements.

