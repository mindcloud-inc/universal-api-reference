# UKG Pro: Get Employee Multiple Phone Numbers



```
POST https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-employee-multiple-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-employee-multiple-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-employee-multiple-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeId` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native UKG Pro API returns.

## Native endpoint

Through the native UKG Pro API, this operation is `GET personnel/v1/employee-multi-phone-numbers` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-multiple-phone-numbers.md) for the provider-specific parameters and requirements.

