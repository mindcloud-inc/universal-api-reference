# Porsline: Retrieve Survey



```
POST https://connect.mindcloud.co/v2/universal/apps/porsline/actions/retrieve-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Porsline `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porsline/actions/retrieve-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "survey_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/porsline/actions/retrieve-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "survey_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `survey_id` | number | yes | The id of the target survey. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "closed": true,
      "labels": [
        "string"
      ],
      "language": "string",
      "name": "Ava Chen",
      "previewCode": "string",
      "reportCode": "string",
      "submittedResponses": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the survey is active. |
| `closed` | boolean | Whether the survey is closed. |
| `labels` | array<string> | Survey labels. |
| `language` | string | Survey language. |
| `name` | string | Survey name. |
| `previewCode` | string | Preview code. |
| `reportCode` | string | Report code. |
| `submittedResponses` | number | Submitted response count. |

## Native endpoint

Through the native Porsline API, this operation is `GET /api/v2/surveys/:survey_id/` (base URL `https://survey.porsline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-survey.md) for the provider-specific parameters and requirements.

