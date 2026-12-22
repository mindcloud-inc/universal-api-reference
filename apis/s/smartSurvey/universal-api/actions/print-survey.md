# SmartSurvey: Print Survey

Renders a SmartSurvey survey as HTML, Word, or PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/print-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/print-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "t": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/print-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "t": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | The survey id of the survey you want to print |
| `t` | number | yes | The output type you want to print the survey as. Options: 1: Word doc \| 2: HTML \| 3: PDF |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `st` | number | no | The survey translation id to print the survey in. |
| `dst` | boolean | no | Whether to include the title of the survey. (default: true) |
| `dsl` | boolean | no | Whether to include the logo. (default: true) |
| `qn` | boolean | no | Whether to include question numbers. (default: true) |
| `pn` | boolean | no | Whether to include page numbers. (default: true) |
| `pt` | boolean | no | Whether to include page headings. (default: true) |
| `pd` | boolean | no | Whether to include page descriptions. (default: true) |
| `pb` | boolean | no | Whether to include page breaks. (default: true) |
| `pqb` | boolean | no | Whether to prevent breaking questions across pages. (default: true) |
| `qf` | boolean | no | Whether to strip HTML tags from all questions. (default: false) |
| `of` | boolean | no | Whether to strip HTML tags from all answer choices. (default: false) |
| `stbg` | string | no | The background color of the survey title. (default: #1170a8 - dark blue) |
| `stc` | string | no | The color of the survey title text. (default: #FFFFFF - white) |
| `slbg` | string | no | The background color of the survey logo. (default: #FFFFFF - white) |
| `ptbg` | string | no | The background color of the page title. (default: #424242 - dark gray/black) |
| `ptc` | string | no | The color of the page title text. (default: #FFFFFF - white) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native SmartSurvey API, this operation is `GET /surveys/{surveyId}/print` (base URL `https://api.smartsurvey.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/print-survey.md) for the provider-specific parameters and requirements.

