# Numbers API: Get Random Fact



```
POST https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-random-fact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Numbers API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-random-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-random-fact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes |  |
| `min` | number | no |  |
| `max` | number | no |  |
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

Through the native Numbers API API, this operation is `GET /random/:type` (base URL `http://numbersapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-fact.md) for the provider-specific parameters and requirements.

