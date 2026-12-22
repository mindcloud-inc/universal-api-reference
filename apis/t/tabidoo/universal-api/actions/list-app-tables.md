# Tabidoo: List App Tables

Retrieves tables for an application in Tabidoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/list-app-tables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tabidoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/list-app-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tabidoo/actions/list-app-tables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | The Tabidoo application ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "header": "string",
      "id": "string",
      "internalNameApi": "Ava Chen",
      "items": [
        [
          {}
        ]
      ],
      "scripts": [
        [
          {}
        ]
      ],
      "settings": {
        "userFilters": [
          [
            {}
          ]
        ]
      },
      "shortid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `header` | string | Table header. |
| `id` | string | Table ID. |
| `internalNameApi` | string | Internal API name of the table. |
| `items[]` | array<object> | Table fields. |
| `items[].header` | string | Field header. |
| `items[].metadata` | object | Field metadata. |
| `items[].metadata.description` | string | Field description. |
| `items[].metadata.filterableFields[]` | array<string> | Filterable linked-field keys. |
| `items[].metadata.required` | boolean | Whether the field is required. |
| `items[].name` | string | Field name. |
| `items[].type` | string | Field data type. |
| `scripts[]` | array<object> | Table form scripts. |
| `scripts[].name` | string | Script name. |
| `scripts[].script` | string | Script body. |
| `settings` | object | Table settings. |
| `settings.userFilters[]` | array<object> | Predefined user filters. |
| `shortid` | string | Table short ID. |

## Native endpoint

Through the native Tabidoo API, this operation is `GET /apps/:appId/tables` (base URL `https://app.tabidoo.cloud/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-app-tables.md) for the provider-specific parameters and requirements.

