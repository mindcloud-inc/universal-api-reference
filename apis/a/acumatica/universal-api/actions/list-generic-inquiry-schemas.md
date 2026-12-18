# Acumatica: List Generic Inquiry Schemas

Lists fields, types, keys and parameters for exposed Acumatica Generic Inquiries.

```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiry-schemas
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiry-schemas?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiry-schemas?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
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

