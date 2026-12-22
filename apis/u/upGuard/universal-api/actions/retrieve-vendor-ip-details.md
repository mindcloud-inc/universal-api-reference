# UpGuard: Retrieve Vendor IP Details

Retrieves details for a vendor IP address in UpGuard.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-vendor-ip-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-vendor-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vendorPrimaryHostname": "Ava Chen",
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-vendor-ip-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vendorPrimaryHostname": "Ava Chen",
      "ip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vendorPrimaryHostname` | string | yes | The primary hostname of the vendor to show the IP detail for. |
| `ip` | string | yes | The IP address to retrieve details for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "domains": [
        {
          "automatedScore": 1,
          "hostname": "Ava Chen"
        }
      ],
      "ip": "string",
      "owner": "string",
      "sources": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `domains[].automatedScore` | number |  |
| `domains[].hostname` | string |  |
| `ip` | string |  |
| `owner` | string |  |
| `sources[]` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /vendor/ip` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-vendor-ip-details.md) for the provider-specific parameters and requirements.

