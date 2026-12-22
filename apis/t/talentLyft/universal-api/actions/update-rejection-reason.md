# TalentLyft: Update Rejection Reason

Updates an existing rejection reason in TalentLyft.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLyft/actions/update-rejection-reason/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLyft `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLyft/actions/update-rejection-reason/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLyft/actions/update-rejection-reason/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The TalentLyft rejection reason ID. |
| `name` | string | no | The updated rejection reason name. |
| `type` | string | no | The updated rejection reason type. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TalentLyft API returns.

## Native endpoint

Through the native TalentLyft API, this operation is `PUT /v2/rejection_reasons/:id` (base URL `https://api.talentlyft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-rejection-reason.md) for the provider-specific parameters and requirements.

