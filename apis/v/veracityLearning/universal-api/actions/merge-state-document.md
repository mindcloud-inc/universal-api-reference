# Veracity Learning: Merge State Document

Updates a state document in Veracity Learning by merging content.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-state-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-state-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "string",
    "agent": {},
    "stateId": "string",
    "document": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-state-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "string",
      "agent": {},
      "stateId": "string",
      "document": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes | Target activity IRI. |
| `agent` | object | yes | xAPI Agent JSON object identifying the learner or actor. |
| `registration` | string | no | Optional registration UUID. |
| `stateId` | string | yes | Exact state document identifier. |
| `document` | object | yes | JSON state document patch to merge. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Veracity Learning API returns.

## Native endpoint

Through the native Veracity Learning API, this operation is `POST /activities/state` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-state-document.md) for the provider-specific parameters and requirements.

