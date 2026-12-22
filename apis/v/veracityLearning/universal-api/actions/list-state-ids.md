# Veracity Learning: List State IDs

Lists state document IDs from Veracity Learning.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-state-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-state-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string",
    "agent": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-state-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string",
      "agent": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes | Activity id associated with these state documents |
| `agent` | object | yes | Agent object associated with these state documents |
| `registration` | string | no | Registration id associated with these state documents |
| `since` | date | no | Only return state ids updated since this timestamp |

## Response

```json
{
  "success": true,
  "data": [
    {
      "stateId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stateId` | string | State document identifier available for the requested activity and agent. |

## Native endpoint

Through the native Veracity Learning API, this operation is `GET /activities/state` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-state-ids.md) for the provider-specific parameters and requirements.

