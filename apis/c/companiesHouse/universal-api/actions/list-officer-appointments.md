# Companies House: List Officer Appointments

Retrieves officer appointments from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-officer-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-officer-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "officerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/list-officer-appointments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "officerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `officerId` | string | yes | The officer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_count": 1,
      "etag": "string",
      "inactive_count": 1,
      "is_corporate_officer": true,
      "items": [
        "string"
      ],
      "items_per_page": 1,
      "kind": "string",
      "links": {},
      "name": "Ava Chen",
      "resigned_count": 1,
      "start_index": 1,
      "total_results": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_count` | number |  |
| `etag` | string |  |
| `inactive_count` | number |  |
| `is_corporate_officer` | boolean |  |
| `items` | array |  |
| `items_per_page` | number |  |
| `kind` | string |  |
| `links` | object |  |
| `name` | string |  |
| `resigned_count` | number |  |
| `start_index` | number |  |
| `total_results` | number |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /officers/:officer_id/appointments` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-officer-appointments.md) for the provider-specific parameters and requirements.

