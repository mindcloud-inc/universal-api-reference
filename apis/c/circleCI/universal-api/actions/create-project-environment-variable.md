# CircleCI: Create Project Environment Variable



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-project-environment-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-project-environment-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/create-project-environment-variable/run', {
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
| `name` | string | no | Environment variable name. |
| `projectSlug` | string | no | Project slug in the form vcs/org/repo. |
| `value` | string | no | Environment variable value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `name` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `POST /project/:project_slug/envvar` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project-environment-variable.md) for the provider-specific parameters and requirements.

