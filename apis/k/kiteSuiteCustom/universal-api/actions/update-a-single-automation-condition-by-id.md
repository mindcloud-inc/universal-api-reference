# Kite Suite: Update a single automation condition by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-single-automation-condition-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-single-automation-condition-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-single-automation-condition-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The automation condition ID |
| `workspace` | string | no |  |
| `createdBy` | string | no |  |
| `eventType` | string | no |  |
| `trigger` | object | no |  |
| `events[]` | array | no |  |
| `actions[]` | array | no |  |
| `description` | string | no |  |
| `isActive` | boolean | no |  |
| `isTrashed` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        "string"
      ],
      "createdBy": "string",
      "description": "string",
      "events": [
        "string"
      ],
      "eventType": "string",
      "isActive": true,
      "isTrashed": true,
      "trigger": {},
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array |  |
| `createdBy` | string | The ID of the user who created the automation |
| `description` | string |  |
| `events` | array |  |
| `eventType` | string | The type of event |
| `isActive` | boolean |  |
| `isTrashed` | boolean |  |
| `trigger` | object |  |
| `workspace` | string | The ID of the workspace |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/automation/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-single-automation-condition-by-id.md) for the provider-specific parameters and requirements.

