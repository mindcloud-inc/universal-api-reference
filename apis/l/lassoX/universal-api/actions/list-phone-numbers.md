# Lasso X: List Phone Numbers

Retrieves phone numbers for a Lasso X entity.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lasso_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-phone-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lasso_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lasso_id` | string | yes | Lasso ID, for example CVR-1-34580820. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cvr": 1,
      "phoneNumbers": [
        {
          "added": "2026-05-07T12:00:00.000Z",
          "anonymousPrepaidIndicator": true,
          "cvr": 1,
          "movementDate": "2026-05-07T12:00:00.000Z",
          "pNumber": 1,
          "supplier": "string",
          "telephoneNumber": 1
        }
      ],
      "robinson": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cvr` | number |  |
| `phoneNumbers[].added` | date |  |
| `phoneNumbers[].anonymousPrepaidIndicator` | boolean |  |
| `phoneNumbers[].cvr` | number |  |
| `phoneNumbers[].movementDate` | date |  |
| `phoneNumbers[].pNumber` | number |  |
| `phoneNumbers[].supplier` | string |  |
| `phoneNumbers[].telephoneNumber` | number |  |
| `robinson` | boolean |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /data/teledata/:lassoId/phonenumbers` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-phone-numbers.md) for the provider-specific parameters and requirements.

