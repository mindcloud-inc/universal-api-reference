# Businesslogic.online: Describe Calculator

Retrieves calculator input and output schemas from Businesslogic.online.

```
POST https://connect.mindcloud.co/v2/universal/apps/businesslogiconline/actions/describe-calculator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Businesslogic.online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/businesslogiconline/actions/describe-calculator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/businesslogiconline/actions/describe-calculator/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "available_data": {},
      "expected_input": {},
      "expected_output": {},
      "name": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available_data` | object | Provider-supplied object describing any extra available calculator data. |
| `expected_input` | object | JSON Schema describing the calculator input payload. |
| `expected_output` | object | JSON Schema describing the calculator output payload. |
| `name` | string | Calculator name returned by the describe endpoint. |
| `version` | string | Calculator version returned by the describe endpoint. |

## Native endpoint

Through the native Businesslogic.online API, this operation is `GET /describe` (base URL `https://api.businesslogic.online`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-calculator.md) for the provider-specific parameters and requirements.

