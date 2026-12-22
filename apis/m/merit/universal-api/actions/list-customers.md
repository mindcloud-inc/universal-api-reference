# Merit: List Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-customers/run', {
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
| `Name` | string | no | Broad-match customer name filter from Merit docs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ChangedDate": "2026-05-07T12:00:00.000Z",
      "CountryCode": "string",
      "CustomerId": "string",
      "Email": "ava@example.com",
      "Name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ChangedDate` | date |  |
| `CountryCode` | string |  |
| `CustomerId` | string |  |
| `Email` | string |  |
| `Name` | string |  |

## Native endpoint

Through the native Merit API, this operation is `POST v1/getcustomers` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

