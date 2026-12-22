# Routee: Track a Number Lookup request

Tracks a number lookup request in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-a-number-lookup-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-a-number-lookup-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lookupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/track-a-number-lookup-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lookupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lookupId` | string | yes | The id of the single HLR lookup record |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicationName": "Ava Chen",
      "createdAt": "string",
      "details": {
        "country": {
          "code": "string",
          "isoA3Code": "string",
          "localeName": "Ava Chen",
          "name": "Ava Chen"
        },
        "imsi": "string",
        "mcc": "string",
        "network": {
          "mnc": "string",
          "name": "Ava Chen"
        },
        "ported": true,
        "portedNetwork": {
          "mnc": "string",
          "name": "Ava Chen"
        },
        "roamingNetwork": {
          "country": "string",
          "countryIsoCode": "string",
          "mmc": "string",
          "mnc": "string",
          "network": "string",
          "state": "string"
        }
      },
      "label": "string",
      "lookupId": "string",
      "price": "string",
      "statusInfo": {
        "description": "string",
        "status": "string",
        "updatedAt": "string"
      },
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicationName` | string |  |
| `createdAt` | string |  |
| `details` | object |  |
| `details.country` | object |  |
| `details.country.code` | string |  |
| `details.country.isoA3Code` | string |  |
| `details.country.localeName` | string |  |
| `details.country.name` | string |  |
| `details.imsi` | string |  |
| `details.mcc` | string |  |
| `details.network` | object |  |
| `details.network.mnc` | string |  |
| `details.network.name` | string |  |
| `details.ported` | boolean |  |
| `details.portedNetwork` | object |  |
| `details.portedNetwork.mnc` | string |  |
| `details.portedNetwork.name` | string |  |
| `details.roamingNetwork` | object |  |
| `details.roamingNetwork.country` | string |  |
| `details.roamingNetwork.countryIsoCode` | string |  |
| `details.roamingNetwork.mmc` | string |  |
| `details.roamingNetwork.mnc` | string |  |
| `details.roamingNetwork.network` | string |  |
| `details.roamingNetwork.state` | string |  |
| `label` | string |  |
| `lookupId` | string |  |
| `price` | string |  |
| `statusInfo` | object |  |
| `statusInfo.description` | string |  |
| `statusInfo.status` | string |  |
| `statusInfo.updatedAt` | string |  |
| `to` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /lookup/:lookupId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/track-a-number-lookup-request.md) for the provider-specific parameters and requirements.

