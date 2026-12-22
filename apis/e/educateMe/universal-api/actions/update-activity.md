# EducateMe: Update Activity

Updates an existing activity in EducateMe.

```
POST https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/update-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EducateMe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/update-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string",
    "title": "string",
    "mainHtml": "string",
    "isDraft": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/educateMe/actions/update-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string",
      "title": "string",
      "mainHtml": "string",
      "isDraft": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes |  |
| `title` | string | yes |  |
| `mainHtml` | string | yes |  |
| `isDraft` | boolean | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiAssessment": {},
      "certification": {},
      "feedbackRequired": true,
      "homeAssignment": {},
      "id": "string",
      "isDraft": true,
      "mainHtml": "string",
      "module": {},
      "order": 1,
      "peerReview": {},
      "quiz": {},
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiAssessment` | object |  |
| `certification` | object |  |
| `feedbackRequired` | boolean |  |
| `homeAssignment` | object |  |
| `id` | string |  |
| `isDraft` | boolean |  |
| `mainHtml` | string |  |
| `module` | object |  |
| `order` | number |  |
| `peerReview` | object |  |
| `quiz` | object |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native EducateMe API, this operation is `POST /activities/:activityId/update` (base URL `https://api.educate-me.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-activity.md) for the provider-specific parameters and requirements.

