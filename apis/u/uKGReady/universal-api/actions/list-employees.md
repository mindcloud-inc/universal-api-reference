# UKG Ready: List Employees



```
POST https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-employees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Ready `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-employees/run', {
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
| `companyID` | string | no | Leave blank to use the company from your connection. Enter a Company ID or !short_name to override it. Default: `{{credentials.companyId}}`. Example: `Uses the connected company`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dates": {
        "hired": "string",
        "started": "string",
        "terminated": "string"
      },
      "einName": "Ava Chen",
      "employeeId": "string",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "Links": {
        "badges": "https://example.com",
        "self": "https://example.com"
      },
      "primaryAccountId": 1,
      "status": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dates.hired` | string |  |
| `dates.started` | string |  |
| `dates.terminated` | string |  |
| `einName` | string |  |
| `employeeId` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `Links.badges` | string |  |
| `Links.self` | string |  |
| `primaryAccountId` | number |  |
| `status` | string |  |
| `username` | string |  |

## Native endpoint

Through the native UKG Ready API, this operation is `GET /v2/companies/:resolvedCid/employees/` (base URL `https://{{credentials.hostname}}/ta/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employees.md) for the provider-specific parameters and requirements.

