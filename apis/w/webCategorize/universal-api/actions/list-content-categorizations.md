# WebCategorize: List Content Categorizations



```
POST https://connect.mindcloud.co/v2/universal/apps/webCategorize/actions/list-content-categorizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebCategorize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webCategorize/actions/list-content-categorizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webCategorize/actions/list-content-categorizations/run', {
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
| `limit` | number | no | Maximum number of records to return, from 1 to 1000. |
| `tag` | string | no | Matching tag. The API supports repeated tag query parameters. Accepts multiple values as an array. |
| `category` | string | no | Matching classification category. The API supports repeated category query parameters. Accepts multiple values as an array. |
| `language` | string | no | Matching language code. The API supports repeated language query parameters. Accepts multiple values as an array. |
| `url` | string | no | Partial URL match. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "feedback": {},
      "id": "string",
      "language": "string",
      "model": 1,
      "predictions": [
        {
          "confidence": "string",
          "id": "string",
          "name": "Ava Chen",
          "score": 1
        }
      ],
      "snippet": "string",
      "status": "string",
      "tags": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | Detected content type. |
| `createdAt` | date | Categorization creation timestamp. |
| `feedback` | object | Feedback object, when available. |
| `id` | string | Content submission ID. |
| `language` | string | Detected language code. |
| `model` | number | Machine-learning model number used for detection. |
| `predictions` | array<object> | Predicted categories. |
| `predictions[].confidence` | string | Prediction confidence bucket. |
| `predictions[].id` | string | Predicted category ID. |
| `predictions[].name` | string | Predicted category name. |
| `predictions[].score` | number | Prediction confidence score. |
| `snippet` | string | Sample of the submitted content. |
| `status` | string | Categorization status. |
| `tags` | array<string> | Tags supplied by the user. |
| `url` | string | Reference URL supplied with the content. |

## Native endpoint

Through the native WebCategorize API, this operation is `GET /html/get/all` (base URL `https://app.webcategorize.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-content-categorizations.md) for the provider-specific parameters and requirements.

