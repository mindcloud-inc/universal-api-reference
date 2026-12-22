# Neon: Create anonymized branch

Creates an anonymized branch in Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/create-project-branch-anonymized/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/create-project-branch-anonymized/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/create-project-branch-anonymized/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes | Neon API parameter project_id |
| `annotation_value` | object | no | Neon API parameter annotation_value |
| `branch_create` | object | no | Neon API parameter branch_create |
| `masking_rules[]` | array<object> | no | Neon API parameter masking_rules |
| `start_anonymization` | boolean | no | Neon API parameter start_anonymization |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branch": {},
      "connection_uris": [
        {}
      ],
      "databases": [
        {}
      ],
      "endpoints": [
        {}
      ],
      "operations": [
        {}
      ],
      "roles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branch` | object |  |
| `connection_uris` | array<object> |  |
| `databases` | array<object> |  |
| `endpoints` | array<object> |  |
| `operations` | array<object> |  |
| `roles` | array<object> |  |

## Native endpoint

Through the native Neon API, this operation is `POST /projects/:project_id/branch_anonymized` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project-branch-anonymized.md) for the provider-specific parameters and requirements.

