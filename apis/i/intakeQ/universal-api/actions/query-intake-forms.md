# IntakeQ: Query Intake Forms

Retrieves intake forms from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-intake-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-intake-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-intake-forms/run', {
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
      "clientEmail": "ava@example.com",
      "clientId": 1,
      "clientName": "Ava Chen",
      "dateCreated": 1,
      "dateSubmitted": 1,
      "externalClientId": "string",
      "id": "string",
      "practitioner": "string",
      "practitionerName": "Ava Chen",
      "questionnaireId": "string",
      "questionnaireName": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientEmail` | string |  |
| `clientId` | number |  |
| `clientName` | string |  |
| `dateCreated` | number |  |
| `dateSubmitted` | number |  |
| `externalClientId` | string |  |
| `id` | string |  |
| `practitioner` | string |  |
| `practitionerName` | string |  |
| `questionnaireId` | string |  |
| `questionnaireName` | string |  |
| `status` | string |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /intakes/summary` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-intake-forms.md) for the provider-specific parameters and requirements.

