# Mixpanel: Query Funnel Report

Retrieves a funnel report from Mixpanel.

```
POST https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-funnel-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mixpanel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-funnel-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "funnelId": "24680",
    "fromDate": "2026-03-01",
    "toDate": "2026-03-12"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/query-funnel-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "funnelId": "24680",
      "fromDate": "2026-03-01",
      "toDate": "2026-03-12"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `funnelId` | number | yes | Saved funnel ID from Mixpanel. Example: `24680`. |
| `fromDate` | string | yes | Inclusive start date in YYYY-MM-DD format. Example: `2026-03-01`. |
| `toDate` | string | yes | Inclusive end date in YYYY-MM-DD format. Example: `2026-03-12`. |
| `length` | number | no | Optional funnel completion window length. Example: `30`. |
| `lengthUnit` | string | no | Unit for the funnel completion window length. Example: `day`. |
| `interval` | number | no | Optional bucket size in days. Example: `7`. |
| `unit` | string | no | Bucket unit: day, week, or month. Example: `day`. |
| `on` | string | no | Property expression to segment the funnel on. Example: `properties["Plan"]`. |
| `where` | string | no | Expression used to filter funnel events. Example: `properties["Browser"] == "Chrome"`. |
| `limit` | number | no | Maximum number of segmentation values to return when using `on`. Example: `25`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | no | Required when authenticating with a Mixpanel service account. Example: `12345`. |
| `workspaceId` | number | no | Optional Mixpanel workspace ID. Example: `98765`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {
        "dates": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta.dates[]` | string | Date buckets returned for the funnel report. |

## Native endpoint

Through the native Mixpanel API, this operation is `GET /query/funnels` (base URL `https://mixpanel.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-funnel-report.md) for the provider-specific parameters and requirements.

