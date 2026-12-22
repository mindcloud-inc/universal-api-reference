# Mailrelay: Get Stats Summary

Retrieves account stats summary from Mailrelay.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-stats-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailrelay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-stats-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endTime": "2026-04-08 23:59:59",
    "startTime": "2026-04-06 00:00:00"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/get-stats-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endTime": "2026-04-08 23:59:59",
      "startTime": "2026-04-06 00:00:00"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endTime` | string | yes | End time in `YYYY-MM-DD HH:MM:SS` format. Example: `2026-04-08 23:59:59`. |
| `startTime` | string | yes | Start time in `YYYY-MM-DD HH:MM:SS` format. Example: `2026-04-06 00:00:00`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bouncedEmails": 1,
      "clicks": 1,
      "deliveredEmails": 1,
      "impressions": 1,
      "processedEmails": 1,
      "sentEmails": 1,
      "softBouncedEmails": 1,
      "uniqueClicks": 1,
      "uniqueImpressions": 1,
      "unsubscribeEvents": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bouncedEmails` | number |  |
| `clicks` | number |  |
| `deliveredEmails` | number |  |
| `impressions` | number |  |
| `processedEmails` | number |  |
| `sentEmails` | number |  |
| `softBouncedEmails` | number |  |
| `uniqueClicks` | number |  |
| `uniqueImpressions` | number |  |
| `unsubscribeEvents` | number |  |

## Native endpoint

Through the native Mailrelay API, this operation is `GET stats` (base URL `https://{{credentials.accountDomain}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stats-summary.md) for the provider-specific parameters and requirements.

