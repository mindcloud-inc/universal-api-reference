# IntakeQ: Get Client Diagnoses

Retrieves client diagnoses from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-client-diagnoses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-client-diagnoses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-client-diagnoses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | The IntakeQ numeric client ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "date": "string",
      "description": "string",
      "endDate": "string",
      "noteId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `date` | string |  |
| `description` | string |  |
| `endDate` | string |  |
| `noteId` | string |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /client/{clientId}/diagnoses` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-diagnoses.md) for the provider-specific parameters and requirements.

