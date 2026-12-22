# Neon: Get advisor issues

Retrieves advisor issues for a project from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-project-advisor-security-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-project-advisor-security-issues/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-project-advisor-security-issues/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `branch_id` | string | no | Neon API parameter branch_id |
| `database_name` | string | no | Neon API parameter database_name |
| `category` | list | no | Neon API parameter category One of: `0`, `1`. |
| `min_severity` | list | no | Neon API parameter min_severity One of: `0`, `1`, `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "issues": [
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
| `issues` | array<object> |  |

## Native endpoint

Through the native Neon API, this operation is `GET /projects/:project_id/advisors` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-advisor-security-issues.md) for the provider-specific parameters and requirements.

