# Emailchef: Update Segment

Updates an existing segment in Emailchef.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailchef/actions/update-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emailchef `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailchef/actions/update-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailchef/actions/update-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | string | yes | The Emailchef segment ID. |
| `instanceIn.name` | string | no |  |
| `instanceIn.description` | string | no |  |
| `instanceIn.listId` | string | no |  |
| `instanceIn.logic` | string | no |  |
| `instanceIn.conditionGroups[].logic` | string | no |  |
| `instanceIn.conditionGroups[].conditions[].fieldId` | string | no |  |
| `instanceIn.conditionGroups[].conditions[].name` | string | no |  |
| `instanceIn.conditionGroups[].conditions[].comparatorId` | string | no |  |
| `instanceIn.conditionGroups[].conditions[].value` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Emailchef API returns.

## Native endpoint

Through the native Emailchef API, this operation is `PUT segments/:segment_id` (base URL `https://app.emailchef.com/apps/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-segment.md) for the provider-specific parameters and requirements.

