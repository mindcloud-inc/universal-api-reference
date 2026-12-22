# GIRITON: Get Agenda Record

Retrieves a specific record from a GIRITON agenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-agenda-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GIRITON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-agenda-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agendaId": "string",
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-agenda-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agendaId": "string",
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agendaId` | string | yes | Agenda ID. |
| `recordId` | string | yes | Agenda record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customFieldId1": "string",
      "customFieldId2": 1,
      "customFieldId3": true,
      "entryTimestamp": "2026-05-07T12:00:00.000Z",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customFieldId1` | string | Custom field value. |
| `customFieldId2` | number | Custom field value. |
| `customFieldId3` | boolean | Custom field value. |
| `entryTimestamp` | date | Agenda record entry timestamp. |
| `id` | string | Agenda record ID. |

## Native endpoint

Through the native GIRITON API, this operation is `GET /agendas/:agendaId/records/:recordId` (base URL `https://rest.giriton.com/system/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agenda-record.md) for the provider-specific parameters and requirements.

