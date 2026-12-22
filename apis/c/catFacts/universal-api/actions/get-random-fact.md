# Cat Facts: Get Random Fact



```
POST https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cat Facts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run', {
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
| `max_length` | number | no | Maximum length of the returned fact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fact": "string",
      "length": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fact` | string | Cat fact text. |
| `length` | number | Length of the fact. |

## Native endpoint

Through the native Cat Facts API, this operation is `GET /fact` (base URL `https://catfact.ninja`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-fact.md) for the provider-specific parameters and requirements.

