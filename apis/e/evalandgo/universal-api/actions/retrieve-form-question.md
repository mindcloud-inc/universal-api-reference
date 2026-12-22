# Evalandgo: Retrieve Form Question

Retrieves a form question from Evalandgo.

```
POST https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-form-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evalandgo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-form-question/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evalandgo/actions/retrieve-form-question/run', {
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
| `id` | string | yes | Question form identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "@id": "string",
      "@type": "string",
      "connected": true,
      "correction": true,
      "explanation": {},
      "explanationFalse": {},
      "help": {},
      "id": 1,
      "inputs": [
        {
          "@id": "string",
          "@type": "string",
          "connected": true,
          "connection": "string",
          "field": {},
          "id": 1,
          "label": "string",
          "type": "string"
        }
      ],
      "label": "string",
      "page": "string",
      "personalData": true,
      "point": 1,
      "position": 1,
      "questionName": "Ava Chen",
      "quiz": true,
      "required": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@id` | string |  |
| `@type` | string |  |
| `connected` | boolean |  |
| `correction` | boolean |  |
| `explanation` | object |  |
| `explanationFalse` | object |  |
| `help` | object |  |
| `id` | number |  |
| `inputs[].@id` | string |  |
| `inputs[].@type` | string |  |
| `inputs[].connected` | boolean |  |
| `inputs[].connection` | string |  |
| `inputs[].field` | object |  |
| `inputs[].id` | number |  |
| `inputs[].label` | string |  |
| `inputs[].type` | string |  |
| `label` | string |  |
| `page` | string |  |
| `personalData` | boolean |  |
| `point` | number |  |
| `position` | number |  |
| `questionName` | string |  |
| `quiz` | boolean |  |
| `required` | boolean |  |

## Native endpoint

Through the native Evalandgo API, this operation is `GET /api/v3/questions/form/:id` (base URL `https://app.evalandgo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-form-question.md) for the provider-specific parameters and requirements.

