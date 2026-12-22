# Google Ads: Generate Ad Group Themes

Generates ad group themes in Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-ad-group-themes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-ad-group-themes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "keywords[]": [
      "string"
    ],
    "adGroups[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/generate-ad-group-themes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "keywords[]": ["string"],
      "adGroups[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Customer ID to generate ad group themes for (without dashes). Example: `1234567890`. |
| `keywords[]` | array<string> | yes | Seed keywords to group into themes. |
| `adGroups[]` | array<string> | yes | Ad group names for thematic grouping. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adGroup": "string",
      "campaign": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adGroup` | string |  |
| `campaign` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId:generateAdGroupThemes` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-ad-group-themes.md) for the provider-specific parameters and requirements.

