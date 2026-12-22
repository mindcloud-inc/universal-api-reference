# Zoho People: Get Organization Info

Retrieves organization details from Zoho People.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-organization-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-organization-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-organization-info/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "addressLine1": "string",
        "addressLine2": "string",
        "city": "string",
        "country": "string",
        "postalCode": "string",
        "state": "string"
      },
      "contactMailId": "string",
      "contactNumber": "string",
      "contactPerson": "string",
      "dateFormat": "string",
      "timeFormat": "string",
      "timeZone": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.addressLine1` | string |  |
| `address.addressLine2` | string |  |
| `address.city` | string |  |
| `address.country` | string |  |
| `address.postalCode` | string |  |
| `address.state` | string |  |
| `contactMailId` | string |  |
| `contactNumber` | string |  |
| `contactPerson` | string |  |
| `dateFormat` | string |  |
| `timeFormat` | string |  |
| `timeZone` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/v3/organization` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-info.md) for the provider-specific parameters and requirements.

