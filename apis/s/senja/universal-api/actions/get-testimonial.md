# Senja: Get Testimonial

Retrieves a testimonial from Senja by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/senja/actions/get-testimonial/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Senja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/senja/actions/get-testimonial/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/senja/actions/get-testimonial/run', {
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
| `id` | string | yes | The Senja testimonial ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "testimonial": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `testimonial` | object | The testimonial returned by Senja for the requested ID. |

## Native endpoint

Through the native Senja API, this operation is `GET /testimonials/:id` (base URL `https://api.senja.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-testimonial.md) for the provider-specific parameters and requirements.

