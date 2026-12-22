# Startquestion: Get Respondent Batch

Retrieves a Startquestion respondent batch by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-respondent-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Startquestion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-respondent-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/get-respondent-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | Batch ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": 1,
      "id": "string",
      "patches": [
        "string"
      ],
      "survey_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | number | Account ID. |
| `id` | string | Batch ID. |
| `patches` | array<string> | Assigned patch IDs. |
| `survey_id` | number | Survey ID. |

## Native endpoint

Through the native Startquestion API, this operation is `GET /respondents/batch` (base URL `https://www.startquestion.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-respondent-batch.md) for the provider-specific parameters and requirements.

