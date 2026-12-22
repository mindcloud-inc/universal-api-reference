# Google Ads: Generate Recommendations

Generates recommendations for your Google Ads account.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-recommendations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-recommendations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-recommendations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID to generate recommendations for (without dashes). Example: `1234567890`. |
| `recommendationTypes[]` | array<string> | no | Optional recommendation types to generate. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advertisingChannelType` | string | no | Optional channel type filter for recommendation generation. Example: `SEARCH`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recommendations": [
        {
          "dismissed": true,
          "resourceName": "Ava Chen",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recommendations[].dismissed` | boolean | Whether the generated recommendation is already dismissed. |
| `recommendations[].resourceName` | string | Resource name of a generated recommendation. |
| `recommendations[].type` | string | Type of generated recommendation. |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/recommendations:generate` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-recommendations.md) for the provider-specific parameters and requirements.

