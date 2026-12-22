# PagePixels Universal API Examples

These examples use the MindCloud API key and PagePixels connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Limits



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "aiAnalysisRequestsCurrentMonthUsage": 1,
      "aiAnalysisRequestsLimit": 1,
      "realLocationBandwidthCurrentMonthUsageInBytes": 1,
      "realLocationBandwidthLimitInBytes": 1,
      "screenshotCurrentMonthUsage": 1,
      "screenshotLimit": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Account Limits action reference](actions/get-account-limits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pagePixels/latest/actions/get-account-limits).

## Capture Next Scheduled Screenshot



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/capture-next-scheduled-screenshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "screenshotConfigurationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/capture-next-scheduled-screenshot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "screenshotConfigurationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "embedUrl": "https://example.com",
      "jobId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Capture Next Scheduled Screenshot action reference](actions/capture-next-scheduled-screenshot.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pagePixels/latest/actions/capture-next-scheduled-screenshot).
