# Formstack: Count Form Submissions

Retrieves submission counts for a form from Formstack.

```
POST https://connect.mindcloud.co/v2/universal/apps/formstack/actions/count-form-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstack/actions/count-form-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formstack/actions/count-form-submissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | list<number> | yes | The ID of the form. |
| `startDate` | date | no | When to start submission count from. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lookbackPeriod` | number | no | How many days to count backwards from (maximum 7). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "totalSubmissions": 1,
      "totalSubmissionsByDay": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `totalSubmissions` | number | Total submissions for the selected form. |
| `totalSubmissionsByDay` | array<object> | Daily submission totals for the selected period. |

## Native endpoint

Through the native Formstack API, this operation is `GET /forms/:formId/submissions/count` (base URL `https://www.formstack.com/api/v2025`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-form-submissions.md) for the provider-specific parameters and requirements.

