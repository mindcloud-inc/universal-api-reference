# Modusign: List Participant Fields

Retrieves participant input fields from Modusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/modusign/actions/list-participant-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modusign/actions/list-participant-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modusign/actions/list-participant-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | The Modusign document ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fields": [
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
| `fields` | array<object> | The participant fields configured on the document. |

## Native endpoint

Through the native Modusign API, this operation is `GET /documents/:documentId/participant-fields` (base URL `https://api.modusign.co.kr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-participant-fields.md) for the provider-specific parameters and requirements.

