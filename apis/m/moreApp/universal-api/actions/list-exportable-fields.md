# MoreApp: List Exportable Fields

Retrieves exportable submission fields from MoreApp.

```
POST https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-exportable-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoreApp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-exportable-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "209321",
    "formId": "69bc27abd8b8b4ce5be6b2ba"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moreApp/actions/list-exportable-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "209321",
      "formId": "69bc27abd8b8b4ce5be6b2ba"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | MoreApp customer identifier. Default: `209321`. |
| `formId` | string | yes | MoreApp form identifier. Default: `69bc27abd8b8b4ce5be6b2ba`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "data": {},
      "message": "string",
      "traceId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Provider error code for the exportable-fields request. |
| `data` | object | Additional provider error payload. |
| `message` | string | Provider message describing the exportable-fields failure. |
| `traceId` | string | MoreApp trace identifier for support and debugging. |
| `type` | string | Provider error type returned by the exportable-fields endpoint. |

## Native endpoint

Through the native MoreApp API, this operation is `GET /api/v1.0/customers/{{customerId}}/forms/{{formId}}/submissions/export/fields` (base URL `https://api.moreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-exportable-fields.md) for the provider-specific parameters and requirements.

