# Geral: Get Link Statistics

Retrieves statistics for a link in Geral.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-link-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-link-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkId": 1,
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-link-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkId": 1,
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkId` | number | yes | The link ID to retrieve statistics for. |
| `startDate` | string | yes | Start date in Y-m-d format, for example 2026-04-01. |
| `endDate` | string | yes | End date in Y-m-d format, for example 2026-04-13. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formatted_date": "string",
      "pageviews": 1,
      "visitors": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formatted_date` | string | Statistic period label. |
| `pageviews` | number | Pageview count. |
| `visitors` | number | Visitor count. |

## Native endpoint

Through the native Geral API, this operation is `GET /statistics/:link_id` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-statistics.md) for the provider-specific parameters and requirements.

