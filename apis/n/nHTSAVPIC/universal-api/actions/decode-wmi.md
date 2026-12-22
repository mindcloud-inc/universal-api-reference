# NHTSA vPIC: Decode WMI

Decodes a WMI with NHTSA vPIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-wmi/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NHTSA vPIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-wmi/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "wmi": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nHTSAVPIC/actions/decode-wmi/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "wmi": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `wmi` | string | yes | A 3-character WMI code or 6-character WMI segment to decode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commonName": "Ava Chen",
      "createdOn": "string",
      "dateAvailableToPublic": "string",
      "make": "string",
      "manufacturerName": "Ava Chen",
      "parentCompanyName": "Ava Chen",
      "updatedOn": "string",
      "url": "https://example.com",
      "vehicleType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commonName` | string |  |
| `createdOn` | string |  |
| `dateAvailableToPublic` | string |  |
| `make` | string |  |
| `manufacturerName` | string |  |
| `parentCompanyName` | string |  |
| `updatedOn` | string |  |
| `url` | string |  |
| `vehicleType` | string |  |

## Native endpoint

Through the native NHTSA vPIC API, this operation is `GET vehicles/DecodeWMI/:wmi` (base URL `https://vpic.nhtsa.dot.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/decode-wmi.md) for the provider-specific parameters and requirements.

