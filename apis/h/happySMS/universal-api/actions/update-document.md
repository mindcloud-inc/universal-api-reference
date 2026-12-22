# Happy SMS: Update Document



```
POST https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/update-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Happy SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/update-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "mindcloud-nonexistent-doc",
    "resource[]": [
      {
        "label": "name",
        "value": "MindCloud Update Test"
      }
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/update-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "mindcloud-nonexistent-doc",
      "resource[]": [{"label":"name","value":"MindCloud Update Test"}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique document identifier. Default: `mindcloud-nonexistent-doc`. |
| `resource[]` | array<object> | yes | Array of document property objects to update. Default: `[{"label":"name","value":"MindCloud Update Test"}]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "key": "string",
          "label": "string",
          "type": "string",
          "value": "string"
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
| `[].key` | string | Generated property key. |
| `[].label` | string | Document property label. |
| `[].type` | string | Document property type. |
| `[].value` | string | Document property value. |

## Native endpoint

Through the native Happy SMS API, this operation is `PUT /api/v1/protected/domain/custom-data/documents/:id` (base URL `https://www.api.nc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-document.md) for the provider-specific parameters and requirements.

