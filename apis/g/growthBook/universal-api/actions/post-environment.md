# GrowthBook: Create a new environment

Creates a new environment in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-environment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-environment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/post-environment/run', {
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
| `id` | string | yes | The ID of the new environment Default: `prj_19g6smo332up7`. |
| `description` | string | no | The description of the new environment |
| `toggleOnList` | boolean | no | Show toggle on feature list |
| `defaultState` | boolean | no | Default state for new features |
| `projects` | list<string> | no |  |
| `parent` | string | no | An environment that the new environment should inherit feature rules from. Requires an enterprise license |

## Response

```json
{
  "success": true,
  "data": [
    {
      "environment": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environment` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `POST /environments` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/post-environment.md) for the provider-specific parameters and requirements.

