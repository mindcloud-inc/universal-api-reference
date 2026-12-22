# Google Forms: Create Scale Question

Creates a scale question in Google Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/create-scale-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/create-scale-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "title": "string",
    "locationIndex": 1,
    "low": 1,
    "high": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/create-scale-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "title": "string",
      "locationIndex": 1,
      "low": 1,
      "high": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The form identifier. |
| `title` | string | yes | Question text shown to respondents. |
| `description` | string | no | Optional help text displayed below the question title. |
| `locationIndex` | number | yes | Where to place the new item in the form. |
| `required` | boolean | no | Require respondents to answer this question. |
| `low` | number | yes | Lowest number in the scale. |
| `high` | number | yes | Highest number in the scale. |
| `lowLabel` | string | no | Optional label for the low end of the scale. |
| `highLabel` | string | no | Optional label for the high end of the scale. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "writeControl": {
        "requiredRevisionId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `writeControl.requiredRevisionId` | string |  |

## Native endpoint

Through the native Google Forms API, this operation is `POST /:formId:batchUpdate` (base URL `https://forms.googleapis.com/v1/forms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-scale-question.md) for the provider-specific parameters and requirements.

