# Acumatica: List Generic Inquiry Schemas

Lists fields, types, keys and parameters for exposed Acumatica Generic Inquiries.

```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiry-schemas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiry-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiry-schemas/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": [
        {
          "name": "Ava Chen",
          "type": "string"
        }
      ],
      "keys": [
        "string"
      ],
      "name": "Ava Chen",
      "parameterizedName": "Ava Chen",
      "parameters": [
        {
          "name": "Ava Chen",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields` | array<object> | Columns exposed by this inquiry. |
| `fields[].name` | string | Exact field name to use in select, filter or orderBy. |
| `fields[].type` | string | OData EDM field type. |
| `keys` | array<string> | Key field names to use for a stable OData order. |
| `name` | string | Exact OData EntitySet for Search By Generic Inquiry. |
| `parameterizedName` | string | FunctionImport name for a parameterized request, if present. |
| `parameters` | array<object> | Input parameters exposed by the function. |
| `parameters[].name` | string | Exact OData input name. |
| `parameters[].type` | string | OData EDM parameter type. |

## Native endpoint

Through the native Acumatica API, this operation is `GET /t/{{credentials.tenant}}/api/odata/gi/$metadata` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generic-inquiry-schemas.md) for the provider-specific parameters and requirements.

