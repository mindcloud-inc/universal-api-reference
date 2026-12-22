# Statsig: List Gates

Retrieves gates from Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/list-gates-get-console-v1-gates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/list-gates-get-console-v1-gates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/list-gates-get-console-v1-gates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idType` | string | no | Filter by idType |
| `type` | string | no | Filter by type |
| `typeReason` | string | no | Filter by typeReason |
| `passRate` | string | no | Filter by pass rate of the gates, as determined by a sampling of overall true/false values returned: 0, 100, or INBETWEEN (pass rate greater than zero but less than 100) |
| `rolloutRate` | string | no | Filter by rollout rate of the gates: 0 (all rules are set to pass 0%), 100 (all rules pass 100% including an "everyone" catch all rule), or INBETWEEN (at least one rule has a pass rate greater than 0 but less than 100) |
| `releasePipelineID` | string | no | Filter by release pipeline ID |
| `teamID` | string | no | Filter by team ID |
| `targetAppID` | string | no | Filter by target app ID |
| `includeArchived` | string | no | Include archived gates in the response |
| `store0100Exposures` | string | no | Filter gates by whether "Store 0/100 Exposures" is enabled. |
| `creatorName` | string | no | Name of the creator. |
| `creatorID` | string | no | ID of the user who created the entity. |
| `tags` | string | no | Filter by tags |
| `limit` | number | no | Results per page |
| `page` | number | no | Page number |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `GET /console/v1/gates` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-gates-get-console-v1-gates.md) for the provider-specific parameters and requirements.

