# Cognito Forms: List View Entries Select Fields With Count



```
POST https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/list-view-entries-select-fields-with-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cognito Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/list-view-entries-select-fields-with-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "viewId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/list-view-entries-select-fields-with-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "viewId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes |  |
| `viewId` | string | yes |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "odataContext": "string",
      "odataCount": 1,
      "value": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `odataContext` | string | OData context URL for the projected entry list. |
| `odataCount` | number | Total count of matching entries. |
| `value` | array<object> | Entries returned by the projected view query. |

## Native endpoint

Through the native Cognito Forms API, this operation is `GET /odata/Forms(:formId)/Views(:viewId)/Entries` (base URL `https://www.cognitoforms.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-view-entries-select-fields-with-count.md) for the provider-specific parameters and requirements.

