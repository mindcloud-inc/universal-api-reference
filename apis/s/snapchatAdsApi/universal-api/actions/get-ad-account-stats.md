# Snapchat Ads: Get Ad Account Stats

Retrieves ad account performance stats from Snapchat Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/snapchatAdsApi/actions/get-ad-account-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snapchat Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatAdsApi/actions/get-ad-account-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "string",
    "granularity": "string",
    "fields": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatAdsApi/actions/get-ad-account-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adAccountId": "string",
      "granularity": "string",
      "fields": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adAccountId` | string | yes | The Snapchat Ad Account ID to report on. |
| `granularity` | string | yes | The reporting granularity, such as TOTAL, DAY, or HOUR. |
| `startTime` | date | no | The report start time in Snapchat's expected timestamp format. |
| `endTime` | date | no | The report end time in Snapchat's expected timestamp format. |
| `fields` | string | yes | Comma-separated Snapchat stats fields to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `breakdown` | string | no | Optional Snapchat stats breakdown. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "request_id": "string",
      "request_status": "string",
      "total_stats": {
        "impressions": 1,
        "spend": 1,
        "swipes": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `request_id` | string |  |
| `request_status` | string |  |
| `total_stats.impressions` | number |  |
| `total_stats.spend` | number |  |
| `total_stats.swipes` | number |  |

## Native endpoint

Through the native Snapchat Ads API, this operation is `GET /adaccounts/:adAccountId/stats` (base URL `https://adsapi.snapchat.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ad-account-stats.md) for the provider-specific parameters and requirements.

