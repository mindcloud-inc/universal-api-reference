# Leadspicker: Get Sequence Message

Retrieves a sequence message from Leadspicker.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/get-sequence-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadspicker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/get-sequence-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sequenceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/get-sequence-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sequenceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sequenceId` | number | yes | Leadspicker sequence message identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "after_connection": true,
      "child_relations": [
        {}
      ],
      "created": "2026-05-07T12:00:00.000Z",
      "custom_action_url": "https://example.com",
      "delay_days": 1,
      "delay_hours": 1,
      "id": 1,
      "include_unsubscribe_footer": true,
      "is_quick_followup": true,
      "is_reply": true,
      "message": "string",
      "missing_variables": [
        "string"
      ],
      "outreach_step_type": "string",
      "parent_relations": [
        {}
      ],
      "position": {},
      "preconditions": [
        {}
      ],
      "project_id": 1,
      "rephrase_status": "string",
      "required_sentiment_level": "string",
      "skippable": true,
      "subject": "string",
      "undefined_variables": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `after_connection` | boolean |  |
| `child_relations` | array<object> |  |
| `created` | date |  |
| `custom_action_url` | string |  |
| `delay_days` | number |  |
| `delay_hours` | number |  |
| `id` | number |  |
| `include_unsubscribe_footer` | boolean |  |
| `is_quick_followup` | boolean |  |
| `is_reply` | boolean |  |
| `message` | string |  |
| `missing_variables` | array<string> |  |
| `outreach_step_type` | string |  |
| `parent_relations` | array<object> |  |
| `position` | object |  |
| `preconditions` | array<object> |  |
| `project_id` | number |  |
| `rephrase_status` | string |  |
| `required_sentiment_level` | string |  |
| `skippable` | boolean |  |
| `subject` | string |  |
| `undefined_variables` | array<string> |  |

## Native endpoint

Through the native Leadspicker API, this operation is `GET /app/sb/api/sequence/:sequence_id` (base URL `https://app.leadspicker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sequence-message.md) for the provider-specific parameters and requirements.

