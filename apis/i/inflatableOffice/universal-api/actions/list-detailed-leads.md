# InflatableOffice: List Detailed Leads

Retrieves leads with detailed fields from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-detailed-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amountpaid": 1,
      "contactid": "string",
      "cust": {},
      "deliverytype": "string",
      "eventcity": "string",
      "eventcountry": "string",
      "eventendtime": "string",
      "eventname": "Ava Chen",
      "eventorganization": "string",
      "eventstarttime": "string",
      "eventstate": "string",
      "eventstreet": "string",
      "eventzip": "string",
      "href": "string",
      "id": "string",
      "payments": {},
      "rentals": [
        {}
      ],
      "requestTime": 1,
      "status": {},
      "statusid": "string",
      "surface": "string",
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountpaid` | number |  |
| `contactid` | string |  |
| `cust` | object |  |
| `deliverytype` | string |  |
| `eventcity` | string |  |
| `eventcountry` | string |  |
| `eventendtime` | string |  |
| `eventname` | string |  |
| `eventorganization` | string |  |
| `eventstarttime` | string |  |
| `eventstate` | string |  |
| `eventstreet` | string |  |
| `eventzip` | string |  |
| `href` | string |  |
| `id` | string |  |
| `payments` | object |  |
| `rentals` | array<object> |  |
| `requestTime` | number |  |
| `status` | object |  |
| `statusid` | string |  |
| `surface` | string |  |
| `total` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /leads` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-detailed-leads.md) for the provider-specific parameters and requirements.

