# Stacker: List Fields

Retrieves fields for a Stacker object.

```
POST https://connect.mindcloud.co/v2/universal/apps/stacker/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stacker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stacker/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "objectSid": "string",
    "stackId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stacker/actions/list-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "objectSid": "string",
      "stackId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Stacker account ID sent as the X-Account-Id header. |
| `objectSid` | string | yes | Object SID from the Stacker endpoint path. |
| `stackId` | string | yes | Stacker stack ID sent as the X-Stack-Id header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_name": "Ava Chen",
      "dropdown_options": [
        {}
      ],
      "label": "string",
      "sid": "string",
      "target_object_sid": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_name` | string | Field API name. |
| `dropdown_options` | array<object> | Dropdown options when the field is a dropdown. |
| `label` | string | Human-readable field label. |
| `sid` | string | Field SID. |
| `target_object_sid` | string | Target object SID for lookup-style fields. |
| `type` | string | Stacker field type. |

## Native endpoint

Through the native Stacker API, this operation is `GET /api/external/objects/:object_sid/fields/` (base URL `https://api.go.stackerhq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

