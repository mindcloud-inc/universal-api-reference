# Leadberry: Search Profiles



```
POST https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/search-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadberry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/search-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadberry/actions/search-profiles/run', {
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
| `aid` | string | no |  |
| `endDate` | string | no |  |
| `leadScoreLevel` | string | no |  |
| `pid` | string | no |  |
| `showBank` | string | no |  |
| `showGov` | string | no |  |
| `showHospital` | string | no |  |
| `showHotel` | string | no |  |
| `showSchools` | string | no |  |
| `startDate` | string | no |  |
| `token` | string | no |  |
| `wid` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Leadberry API returns.

## Native endpoint

Through the native Leadberry API, this operation is `POST /data/queryProfiles` (base URL `https://app.leadberry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-profiles.md) for the provider-specific parameters and requirements.

