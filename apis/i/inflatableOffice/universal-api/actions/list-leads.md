# InflatableOffice: List Leads

Retrieves leads from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-leads/run', {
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
      "amountpaid": "string",
      "contactid": "string",
      "createtimeUtc": "string",
      "deliverytype": "string",
      "eventcity": "string",
      "eventcountry": "string",
      "eventduration": "string",
      "eventname": "Ava Chen",
      "eventorganization": "string",
      "eventstarttime": "string",
      "eventstarttimeUtc": "string",
      "eventstate": "string",
      "eventstreet": "string",
      "eventzip": "string",
      "href": "string",
      "id": "string",
      "modifiedtimeUtc": "string",
      "requestTime": 1,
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
| `amountpaid` | string |  |
| `contactid` | string |  |
| `createtimeUtc` | string |  |
| `deliverytype` | string |  |
| `eventcity` | string |  |
| `eventcountry` | string |  |
| `eventduration` | string |  |
| `eventname` | string |  |
| `eventorganization` | string |  |
| `eventstarttime` | string |  |
| `eventstarttimeUtc` | string |  |
| `eventstate` | string |  |
| `eventstreet` | string |  |
| `eventzip` | string |  |
| `href` | string |  |
| `id` | string |  |
| `modifiedtimeUtc` | string |  |
| `requestTime` | number |  |
| `statusid` | string |  |
| `surface` | string |  |
| `total` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /leads` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

