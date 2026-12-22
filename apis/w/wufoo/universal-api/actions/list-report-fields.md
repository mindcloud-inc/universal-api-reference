# Wufoo: List Report Fields

Retrieves fields from a specific Wufoo report.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/list-report-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The report hash or identifier whose fields to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "choices": [
        {}
      ],
      "classNames": "Ava Chen",
      "defaultVal": "string",
      "hasOtherField": true,
      "id": "string",
      "instructions": "string",
      "isRequired": 1,
      "page": 1,
      "subFields": [
        {}
      ],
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
| `choices` | array<object> | Selectable choices when present. |
| `classNames` | string | Custom class names when present. |
| `defaultVal` | string | Default value when present. |
| `hasOtherField` | boolean | Whether the field supports an Other option. |
| `id` | string | The report field identifier. |
| `instructions` | string | Field instructions when present. |
| `isRequired` | number | Whether the field is required. |
| `page` | number | The page number for the field. |
| `subFields` | array<object> | Sub-fields when present. |
| `title` | string | The report field title. |
| `type` | string | The report field type. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /reports/:identifier/fields.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-report-fields.md) for the provider-specific parameters and requirements.

