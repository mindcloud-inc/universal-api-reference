# Lokalise: Retrieve Project

Retrieves a project from Lokalise.

```
POST https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/retrieve-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lokalise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/retrieve-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/retrieve-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | no | Lokalise project identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base_language_iso": "string",
      "description": "string",
      "name": "Ava Chen",
      "project_id": "string",
      "project_type": "string",
      "team_id": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_language_iso` | string |  |
| `description` | string |  |
| `name` | string |  |
| `project_id` | string |  |
| `project_type` | string |  |
| `team_id` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native Lokalise API, this operation is `GET /projects/:project_id` (base URL `https://api.lokalise.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-project.md) for the provider-specific parameters and requirements.

