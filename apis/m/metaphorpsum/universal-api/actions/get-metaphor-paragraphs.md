# Metaphorpsum: Get Metaphor Paragraphs



```
POST https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metaphorpsum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paragraphCount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paragraphCount": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paragraphCount` | number | yes | Number of paragraphs to generate (1–20). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `text` | string | Generated Metaphorpsum placeholder text. |

## Native endpoint

Through the native Metaphorpsum API, this operation is `GET /paragraphs/:paragraphCount?format=json` (base URL `https://lorem.casjay.coffee`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-metaphor-paragraphs.md) for the provider-specific parameters and requirements.

