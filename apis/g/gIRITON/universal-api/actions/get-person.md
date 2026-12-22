# GIRITON: Get Person

Retrieves a specific person from GIRITON.

```
POST https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GIRITON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/get-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Person ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "departments": [
        {}
      ],
      "email": "ava@example.com",
      "employmentEndDate": "string",
      "employmentStartDate": "string",
      "entryTimestamp": "2026-05-07T12:00:00.000Z",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "number": "string",
      "presenceCardIds": [
        "string"
      ],
      "tags": [
        "string"
      ],
      "weeklyWorkHourFund": 1,
      "weeklyWorkHourFundTotal": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departments` | array<object> | Department assignments. |
| `email` | string | Work email address. |
| `employmentEndDate` | string | Employment end date as returned by GIRITON. |
| `employmentStartDate` | string | Employment start date as returned by GIRITON. |
| `entryTimestamp` | date | Person entry timestamp. |
| `firstName` | string | First name. |
| `id` | string | Person ID. |
| `lastName` | string | Last name. |
| `number` | string | Person number. |
| `presenceCardIds` | array<string> | Presence card IDs. |
| `tags` | array<string> | Person tags. |
| `weeklyWorkHourFund` | number | Weekly work hour fund. |
| `weeklyWorkHourFundTotal` | number | Total weekly work hour fund. |

## Native endpoint

Through the native GIRITON API, this operation is `GET /hr/person/:id` (base URL `https://rest.giriton.com/system/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

