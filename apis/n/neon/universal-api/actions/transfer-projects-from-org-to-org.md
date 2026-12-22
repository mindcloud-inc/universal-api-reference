# Neon: Transfer projects between organizations

Transfers projects between organizations in Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/transfer-projects-from-org-to-org/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/transfer-projects-from-org-to-org/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "source_org_id": "string",
    "destination_org_id": "string",
    "project_ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/transfer-projects-from-org-to-org/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "source_org_id": "string",
      "destination_org_id": "string",
      "project_ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `source_org_id` | string | yes | Neon API parameter source_org_id |
| `destination_org_id` | string | yes | Neon API parameter destination_org_id |
| `project_ids[]` | array<string> | yes | Neon API parameter project_ids |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |

## Native endpoint

Through the native Neon API, this operation is `POST /organizations/:source_org_id/projects/transfer` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/transfer-projects-from-org-to-org.md) for the provider-specific parameters and requirements.

