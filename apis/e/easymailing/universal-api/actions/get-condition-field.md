# Easymailing: Get Condition Field

Retrieves a condition field from Easymailing.

```
POST https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-condition-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easymailing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-condition-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audienceUuid": "string",
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easymailing/actions/get-condition-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audienceUuid": "string",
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
| `audienceUuid` | string | yes | Audience UUID. |
| `uuid` | string | yes | Condition field UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "inputType": "string",
      "multiple": true,
      "name": "Ava Chen",
      "operators": {
        "contains": "string",
        "ends": {
          "with": "string"
        },
        "is": {
          "not": "string"
        },
        "not": {
          "contains": "string",
          "ends": {
            "with": "string"
          },
          "start": {
            "with": "string"
          }
        },
        "start": {
          "with": "string"
        }
      },
      "options": {},
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `inputType` | string |  |
| `multiple` | boolean |  |
| `name` | string |  |
| `operators.contains` | string |  |
| `operators.ends.with` | string |  |
| `operators.is` | string |  |
| `operators.is.not` | string |  |
| `operators.not.contains` | string |  |
| `operators.not.ends.with` | string |  |
| `operators.not.start.with` | string |  |
| `operators.start.with` | string |  |
| `options` | object |  |
| `type` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Easymailing API, this operation is `GET /audiences/{{audienceUuid}}/condition_fields/{{uuid}}` (base URL `https://api.easymailing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-condition-field.md) for the provider-specific parameters and requirements.

