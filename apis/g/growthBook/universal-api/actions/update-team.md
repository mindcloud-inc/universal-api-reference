# GrowthBook: Update a single team

Updates an existing team in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prj_19g6smo332up7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prj_19g6smo332up7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `prj_19g6smo332up7`. |
| `name` | string | no |  |
| `createdBy` | string | no |  |
| `description` | string | no |  |
| `role` | string | no | The global role for members of this team |
| `limitAccessByEnvironment` | boolean | no |  |
| `environments` | list<string> | no | An empty array means 'all environments' |
| `projectRoles[]` | array<object> | no |  |
| `managedBy` | object | no |  |
| `defaultProject` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "team": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `team` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `PUT /teams/:id` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-team.md) for the provider-specific parameters and requirements.

