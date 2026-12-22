# Lasso X: Get Related People History

Retrieves related people history for a CVR entity from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-related-people-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-related-people-history/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-related-people-history/run', {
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
      "": [
        {
          "address": {
            "value": {
              "address1": "string"
            }
          },
          "email": [
            {
              "value": "ava@example.com"
            }
          ],
          "firstName": "Ava",
          "lassoId": "string",
          "lastName": "Chen",
          "lastUpdated": "2026-05-07T12:00:00.000Z",
          "management": [
            {
              "current": true,
              "from": "2026-05-07T12:00:00.000Z",
              "value": {
                "lassoId": "string",
                "name": "Ava Chen"
              }
            }
          ],
          "name": "Ava Chen",
          "owner": [
            {
              "value": {
                "lassoId": "string",
                "ownership": {
                  "from": 1
                }
              }
            }
          ],
          "phone": [
            {
              "value": "string"
            }
          ],
          "type": "string",
          "unitNumber": 1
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
| `[].address.value.address1` | string |  |
| `[].email[].value` | string |  |
| `[].firstName` | string |  |
| `[].lassoId` | string |  |
| `[].lastName` | string |  |
| `[].lastUpdated` | date |  |
| `[].management[].current` | boolean |  |
| `[].management[].from` | date |  |
| `[].management[].value.lassoId` | string |  |
| `[].management[].value.name` | string |  |
| `[].name` | string |  |
| `[].owner[].value.lassoId` | string |  |
| `[].owner[].value.ownership.from` | number |  |
| `[].phone[].value` | string |  |
| `[].type` | string |  |
| `[].unitNumber` | number |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /:lassoId/related/person/history` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-related-people-history.md) for the provider-specific parameters and requirements.

