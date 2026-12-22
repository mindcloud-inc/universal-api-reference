# Vibrato: Retrieve campaign

Retrieves a specific campaign from Vibrato.

```
POST https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vibrato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/retrieve-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID from Vibrato. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign_uuids": [
        "string"
      ],
      "completed_campaign_calls": 1,
      "daily_availability": [
        {}
      ],
      "in_progress_campaign_calls": 1,
      "invalid_campaign_calls": 1,
      "name": "Ava Chen",
      "paused": true,
      "queued_campaign_calls": 1,
      "task_property_to_contact_field": {},
      "task_template": {},
      "task_template_uuid": "string",
      "timezone": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign_uuids` | array<string> |  |
| `completed_campaign_calls` | number |  |
| `daily_availability` | array<object> |  |
| `in_progress_campaign_calls` | number |  |
| `invalid_campaign_calls` | number |  |
| `name` | string |  |
| `paused` | boolean |  |
| `queued_campaign_calls` | number |  |
| `task_property_to_contact_field` | object |  |
| `task_template` | object |  |
| `task_template_uuid` | string |  |
| `timezone` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Vibrato API, this operation is `GET /campaigns/{uuid}/` (base URL `https://api.getvibrato.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-campaign.md) for the provider-specific parameters and requirements.

