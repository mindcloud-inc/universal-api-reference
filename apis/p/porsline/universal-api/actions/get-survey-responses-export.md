# Porsline: Get Survey Responses Export



```
POST https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-responses-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Porsline `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-responses-export/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/porsline/actions/get-survey-responses-export/run', {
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
| `exportFormat` | string | no | Export format. 1: xlsx, 2: csv. |
| `since` | string | no | Limit submitted responders since the specified ISO 8601 datetime. |
| `until` | string | no | Limit submitted responders until the specified ISO 8601 datetime. |
| `sort` | string | no | Sort criteria in the Porsline {col_type},{object_id},{asc\|desc} format. |
| `filter` | number | no | Filter ID to apply on results. |
| `inlineFilter` | string | no | Inline filter expression in the Porsline documented format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | CSV export content returned by Porsline. |

## Native endpoint

Through the native Porsline API, this operation is `GET /api/v2/surveys/:survey_id/responses/export/` (base URL `https://survey.porsline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-responses-export.md) for the provider-specific parameters and requirements.

