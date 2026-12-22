# Veracity Learning: Merge Agent Profile Document

Updates an agent profile document in Veracity Learning by merging content.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-agent-profile-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-agent-profile-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agent": {},
    "profileId": "string",
    "document": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/merge-agent-profile-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agent": {},
      "profileId": "string",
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
| `agent` | object | yes | xAPI Agent JSON object identifying the learner or actor. |
| `profileId` | string | yes | Exact agent profile document identifier. |
| `document` | object | yes | JSON document patch to merge into this agent profile. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Veracity Learning API returns.

## Native endpoint

Through the native Veracity Learning API, this operation is `POST /agents/profile` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-agent-profile-document.md) for the provider-specific parameters and requirements.

