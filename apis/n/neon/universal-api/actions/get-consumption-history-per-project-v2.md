# Neon: Retrieve project consumption metrics

Retrieves project consumption metrics from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-consumption-history-per-project-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-consumption-history-per-project-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-05-07T12:00:00.000Z",
    "to": "2026-05-07T12:00:00.000Z",
    "granularity": "0",
    "org_id": "string",
    "metrics[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-consumption-history-per-project-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-05-07T12:00:00.000Z",
      "to": "2026-05-07T12:00:00.000Z",
      "granularity": "0",
      "org_id": "string",
      "metrics[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | Neon API parameter from |
| `to` | date | yes | Neon API parameter to |
| `granularity` | list | yes | Neon API parameter granularity One of: `0`, `1`, `2`. |
| `org_id` | string | yes | Neon API parameter org_id |
| `metrics[]` | array<string> | yes | Neon API parameter metrics Accepts multiple values as an array. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_ids[]` | array<string> | no | Neon API parameter project_ids Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "projects": [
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
| `pagination` | object |  |
| `projects` | array<object> |  |

## Native endpoint

Through the native Neon API, this operation is `GET /consumption_history/v2/projects` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-consumption-history-per-project-v2.md) for the provider-specific parameters and requirements.

