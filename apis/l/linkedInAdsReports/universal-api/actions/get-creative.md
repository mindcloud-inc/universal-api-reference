# LinkedIn Ads Reports: Get Creative

Retrieves a creative from LinkedIn Ads Reports.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-creative/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn Ads Reports `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-creative/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "123456",
    "creativeId": "urn%3Ali%3AsponsoredCreative%3A123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedInAdsReports/actions/get-creative/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adAccountId": "123456",
      "creativeId": "urn%3Ali%3AsponsoredCreative%3A123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adAccountId` | string | yes | LinkedIn numeric ad account ID. Default: `123456`. |
| `creativeId` | string | yes | LinkedIn numeric creative ID. Default: `urn%3Ali%3AsponsoredCreative%3A123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": "string",
      "campaign": "string",
      "content": {},
      "createdAt": 1,
      "id": "string",
      "lastModifiedAt": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `campaign` | string |  |
| `content` | object |  |
| `createdAt` | number |  |
| `id` | string |  |
| `lastModifiedAt` | number |  |
| `status` | string |  |

## Native endpoint

Through the native LinkedIn Ads Reports API, this operation is `GET /rest/adAccounts/{{adAccountId}}/creatives/{{creativeId}}` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-creative.md) for the provider-specific parameters and requirements.

