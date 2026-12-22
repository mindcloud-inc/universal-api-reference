# MetaSurvey: Delete Survey



```
POST https://connect.mindcloud.co/v2/universal/apps/metaSurvey/actions/delete-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MetaSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metaSurvey/actions/delete-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metaSurvey/actions/delete-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | Survey to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "folderId": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | MetaSurvey survey identifier. |
| `createdAt` | date | When the survey was created. |
| `deletedAt` | date | When the survey was deleted. |
| `folderId` | string | Folder that owned the survey. |
| `publishedAt` | date | When the survey was published. |
| `title` | string | Survey title. |

## Native endpoint

Through the native MetaSurvey API, this operation is `DELETE /admin/survey/:surveyId` (base URL `https://api.getmetasurvey.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-survey.md) for the provider-specific parameters and requirements.

