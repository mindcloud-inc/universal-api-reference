# Numbers API: Get Number Math Fact



```
POST https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-number-math-fact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Numbers API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-number-math-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "number": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-number-math-fact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "number": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `number` | number | yes |  |
| `fragment` | boolean | no |  |
| `notfound` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "found": true,
      "number": 1,
      "text": "string",
      "type": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `found` | boolean |  |
| `number` | number |  |
| `text` | string |  |
| `type` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Numbers API API, this operation is `GET /:number/math` (base URL `http://numbersapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-number-math-fact.md) for the provider-specific parameters and requirements.

