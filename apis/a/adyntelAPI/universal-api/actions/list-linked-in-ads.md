# Adyntel: List LinkedIn Ads

Retrieves LinkedIn ads from Adyntel by company domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/list-linked-in-ads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adyntel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/list-linked-in-ads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/list-linked-in-ads/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedinPageId` | string | no | LinkedIn page ID. Example: `15564`. |
| `companyDomain` | string | no | Company website. Example: `shopify.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ads": [
        {}
      ],
      "continuation_token": "string",
      "is_last_page": true,
      "page_id": "string",
      "total_ads": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ads` | array<object> |  |
| `continuation_token` | string |  |
| `is_last_page` | boolean |  |
| `page_id` | string |  |
| `total_ads` | number |  |

## Native endpoint

Through the native Adyntel API, this operation is `POST /linkedin` (base URL `https://api.adyntel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-linked-in-ads.md) for the provider-specific parameters and requirements.

