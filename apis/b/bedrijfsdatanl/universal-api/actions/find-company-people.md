# Bedrijfsdata.nl: Find Company People



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/find-company-people/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Company name used to find people records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "emailformat": "ava@example.com",
      "employees": {},
      "found": 1,
      "monthlyCredits": 1,
      "namecounts": {
        "changedDate": "2026-05-07T12:00:00.000Z",
        "cocCount": {},
        "name": "Ava Chen",
        "nameids": {},
        "nameMain": "Ava Chen",
        "names": "Ava Chen",
        "text": "Ava Chen"
      },
      "product": "string",
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `emailformat` | string |  |
| `employees` | object |  |
| `found` | number |  |
| `monthlyCredits` | number |  |
| `namecounts.changedDate` | date |  |
| `namecounts.cocCount` | object |  |
| `namecounts.name` | string |  |
| `namecounts.nameids` | object |  |
| `namecounts.nameMain` | string |  |
| `namecounts.names` | string |  |
| `namecounts.text` | string |  |
| `product` | string |  |
| `status` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /people` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-company-people.md) for the provider-specific parameters and requirements.

