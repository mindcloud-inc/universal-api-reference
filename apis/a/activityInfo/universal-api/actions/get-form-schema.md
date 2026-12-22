# ActivityInfo: Get Form Schema

Retrieves a form schema from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-form-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-form-schema/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-form-schema/run', {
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
| `formId` | string | yes | ActivityInfo form ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "databaseId": "string",
      "elements": [
        {}
      ],
      "id": "string",
      "label": "string",
      "parentFormId": "string",
      "schemaVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `databaseId` | string | Owning database ID. |
| `elements` | array<object> | Form fields, section headers, and other elements. |
| `id` | string | Form ID. |
| `label` | string | Form label. |
| `parentFormId` | string | Parent form ID, when this is a subform. |
| `schemaVersion` | string | Server-assigned schema version. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/form/:formId/schema` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-schema.md) for the provider-specific parameters and requirements.

