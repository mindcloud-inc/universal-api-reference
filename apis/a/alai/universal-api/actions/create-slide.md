# Alai: Create Slide

Creates an async slide generation in an Alai presentation.

```
POST https://connect.mindcloud.co/v2/universal/apps/alai/actions/create-slide/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alai/actions/create-slide/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "presentationId": "string",
    "slideContext": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alai/actions/create-slide/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "presentationId": "string",
      "slideContext": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `presentationId` | string | yes | Target presentation identifier. |
| `slideContext` | string | yes | Content for the new slide. |
| `options.additionalInstructions` | string | no | Optional slide styling or layout guidance. |
| `options.slideOrder` | number | no | Optional position index for the new slide. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "generationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `generationId` | string |  |

## Native endpoint

Through the native Alai API, this operation is `POST /presentations/:presentation_id/slides` (base URL `https://slides-api.getalai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-slide.md) for the provider-specific parameters and requirements.

