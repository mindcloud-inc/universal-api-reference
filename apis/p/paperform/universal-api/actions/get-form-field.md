# Paperform: Get Form Field

Retrieves a field from a Paperform form.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slugOrId": "contact-form",
    "fieldKey": "first_name"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slugOrId": "contact-form",
      "fieldKey": "first_name"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slugOrId` | list<string> | yes | Paperform form slug or numeric ID. Example: `contact-form`. |
| `fieldKey` | list<string> | yes | Paperform field key within the selected form. Example: `first_name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "dropdown": {
        "options": [
          "string"
        ]
      },
      "formSlugOrId": "string",
      "key": "string",
      "required": true,
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `dropdown` | object |  |
| `dropdown.options` | array<string> |  |
| `formSlugOrId` | string | Form slug or ID used to build the Paperform editor URL. |
| `key` | string |  |
| `required` | boolean |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id/fields/:field_key` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-field.md) for the provider-specific parameters and requirements.

