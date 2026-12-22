# Abyssale: Duplicate Workspace Template With Custom Name

Duplicates a workspace template into an Abyssale project with a custom name.

```
POST https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/duplicate-workspace-template-with-custom-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Abyssale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/duplicate-workspace-template-with-custom-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyTemplateId": "0c967bd0-4137-4690-ad70-249aa021c68b",
    "name": "My Custom Template",
    "project_id": "d59adee9-4867-11f0-96f2-0a00d9eb8f78"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/duplicate-workspace-template-with-custom-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyTemplateId": "0c967bd0-4137-4690-ad70-249aa021c68b",
      "name": "My Custom Template",
      "project_id": "d59adee9-4867-11f0-96f2-0a00d9eb8f78"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyTemplateId` | string | yes | Workspace template UUID to duplicate Example: `0c967bd0-4137-4690-ad70-249aa021c68b`. |
| `name` | string | yes | Optional custom name for the duplicated template Example: `My Custom Template`. |
| `project_id` | string | yes | Target project ID where the template will be duplicated Example: `d59adee9-4867-11f0-96f2-0a00d9eb8f78`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Abyssale API returns.

## Native endpoint

Through the native Abyssale API, this operation is `POST /workspace-templates/:companyTemplateId/use` (base URL `https://api.abyssale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/duplicate-workspace-template-with-custom-name.md) for the provider-specific parameters and requirements.

