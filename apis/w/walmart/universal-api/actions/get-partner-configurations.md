# Walmart: Get Partner Configurations

Retrieve partner configurations like Seller Account & feed throttling values

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-partner-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-partner-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-partner-configurations/run', {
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
      "configurations": [
        {
          "configuration": {
            "status": "string"
          },
          "configurationName": "Ava Chen"
        }
      ],
      "partner": {
        "partnerDisplayName": "Ava Chen",
        "partnerId": "string",
        "partnerName": "Ava Chen",
        "partnerStoreId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configurations[].configuration.status` | string |  |
| `configurations[].configurationName` | string |  |
| `partner.partnerDisplayName` | string |  |
| `partner.partnerId` | string |  |
| `partner.partnerName` | string |  |
| `partner.partnerStoreId` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/settings/partnerprofile` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partner-configurations.md) for the provider-specific parameters and requirements.

