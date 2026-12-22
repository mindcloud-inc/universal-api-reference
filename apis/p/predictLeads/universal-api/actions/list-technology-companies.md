# PredictLeads: List Technology Companies

Retrieves companies using a technology from PredictLeads.

```
POST https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-technology-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PredictLeads `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-technology-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "technologyIdOrFuzzyName": "Ava Chen"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/predictLeads/actions/list-technology-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "technologyIdOrFuzzyName": "Ava Chen"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `technologyIdOrFuzzyName` | string | yes | Technology ID or fuzzy name. |
| `firstSeenAtFrom` | date | no | Only return technology detections first seen after the given date (ISO 8601). |
| `firstSeenAtUntil` | date | no | Only return technology detections first seen before the given date (ISO 8601). |
| `lastSeenAtFrom` | date | no | Only return technology detections last seen after the given date (ISO 8601). |
| `lastSeenAtUntil` | date | no | Only return technology detections last seen before the given date (ISO 8601). |
| `page` | number | no | Page number of shown items. Default: `1`. |
| `limit` | number | no | Limit the number of shown items per page. Default: `100`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PredictLeads API returns.

## Native endpoint

Through the native PredictLeads API, this operation is `GET /discover/technologies/:technology_id_or_fuzzy_name/technology_detections` (base URL `https://predictleads.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-technology-companies.md) for the provider-specific parameters and requirements.

