# Salesforge: Get Sequence Contact Sending Data

Retrieves sequence contact sending data from Salesforge.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-sequence-contact-sending-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesforge `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-sequence-contact-sending-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceID": "wks_989gtkhm1ir6z8hdv3gjn"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-sequence-contact-sending-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceID": "wks_989gtkhm1ir6z8hdv3gjn"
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
| `workspaceID` | string | yes | Workspace ID for the sending data query. Example: `wks_989gtkhm1ir6z8hdv3gjn`. |
| `sequenceIds` | list<string> | no | Only include sending data for the selected sequences. Accepts multiple values as an array. Example: `seq_q266pc1d33ozbe3et0mes`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Salesforge API returns.

## Native endpoint

Through the native Salesforge API, this operation is `GET /public/v2/workspaces/:workspaceID/sending-data` (base URL `https://api.salesforge.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-sequence-contact-sending-data.md) for the provider-specific parameters and requirements.

