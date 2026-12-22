# Startquestion: Get Survey

Retrieves a survey from Startquestion by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Startquestion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Survey ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers_count": 1,
      "folder": "string",
      "id": 1,
      "pages": [
        {}
      ],
      "status": 1,
      "theme": {},
      "title": "string",
      "type": 1,
      "url_title": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers_count` | number | Number of responses. |
| `folder` | string | Folder name. |
| `id` | number | Survey ID. |
| `pages` | array<object> | Survey pages. |
| `status` | number | Survey status code. |
| `theme` | object | Survey theme settings. |
| `title` | string | Survey title. |
| `type` | number | Survey type code. |
| `url_title` | string | Survey URL slug. |

## Native endpoint

Through the native Startquestion API, this operation is `GET /surveys/:id` (base URL `https://www.startquestion.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey.md) for the provider-specific parameters and requirements.

