# Form.io: List Form Actions

Retrieves actions for a form in Form.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/formio/actions/list-form-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Form.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formio/actions/list-form-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formio/actions/list-form-actions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The form ID to list actions for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "form": "string",
      "handler": [
        "string"
      ],
      "machineName": "Ava Chen",
      "method": [
        "string"
      ],
      "name": "Ava Chen",
      "priority": 1,
      "settings": {},
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `form` | string |  |
| `handler` | array<string> |  |
| `machineName` | string |  |
| `method` | array<string> |  |
| `name` | string |  |
| `priority` | number |  |
| `settings` | object |  |
| `title` | string |  |

## Native endpoint

Through the native Form.io API, this operation is `GET /form/:formId/action` (base URL `https://neabnzbnvbushtk.form.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-actions.md) for the provider-specific parameters and requirements.

