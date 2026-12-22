# Drag'n Survey: Get Human Readable Respondent Responses

Retrieves human-readable responses for a Drag'n Survey respondent.

```
POST https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/get-human-readable-respondent-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Drag'n Survey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/get-human-readable-respondent-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dragnSurvey/actions/get-human-readable-respondent-responses/run', {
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
| `respondentId` | string | no | The Drag'n Survey respondent ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Drag'n Survey API returns.

## Native endpoint

Through the native Drag'n Survey API, this operation is `GET respondents/:respondentId/responses` (base URL `https://developer.dragnsurvey.com/api/v2.0.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-human-readable-respondent-responses.md) for the provider-specific parameters and requirements.

