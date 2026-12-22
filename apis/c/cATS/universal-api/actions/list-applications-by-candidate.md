# CATS: List Applications By Candidate

Retrieves applications for a candidate in CATS.

```
POST https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-applications-by-candidate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CATS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-applications-by-candidate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "candidateId": "411876208"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-applications-by-candidate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "candidateId": "411876208"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `candidateId` | number | yes | The ID of the candidate to return applications for. Example: `411876208`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CATS API returns.

## Native endpoint

Through the native CATS API, this operation is `GET /candidates/:candidate_id/applications` (base URL `https://api.catsone.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-applications-by-candidate.md) for the provider-specific parameters and requirements.

