# UpGuard: Retrieve IP Details

Retrieves details for an IP address in UpGuard.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-ip-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/retrieve-ip-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `ip` | string | yes | The IP address to get details for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": 1,
      "asName": "Ava Chen",
      "country": "string",
      "domains": [
        {
          "automatedScore": 1,
          "hostname": "Ava Chen"
        }
      ],
      "ip": "string",
      "owner": "string",
      "services": [
        "string"
      ],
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
| `asn` | number |  |
| `asName` | string |  |
| `country` | string |  |
| `domains[].automatedScore` | number |  |
| `domains[].hostname` | string |  |
| `ip` | string |  |
| `owner` | string |  |
| `services[]` | string |  |
| `sources[]` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /ip` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-ip-details.md) for the provider-specific parameters and requirements.

