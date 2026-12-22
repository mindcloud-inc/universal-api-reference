# Harness: List Pipelines

Retrieves pipelines from Harness.

```
POST https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-pipelines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harness `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-pipelines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/list-pipelines/run', {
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
| `deployment_type` | string | no | Deployment type to filter pipelines by. |
| `description` | string | no | Filter by pipeline description. |
| `env_names` | list<string> | no | Environment names to filter pipelines by. |
| `filter_identifier` | string | no | Saved filter identifier. |
| `module` | string | no | Harness module included in the pipeline. |
| `name` | string | no | Filter by pipeline name. |
| `order` | string | no | Sort direction. |
| `pipeline_identifiers` | list<string> | no | Pipeline identifiers to include. |
| `repository` | string | no | Repository name to filter pipelines by. |
| `search_term` | string | no | Filter pipelines matching the search term. |
| `service_names` | list<string> | no | Service names to filter pipelines by. |
| `sort` | string | no | Field used for sorting. |
| `tags` | string | no | Filter by tags using key:value syntax. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "identifier": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Pipeline description. |
| `identifier` | string | Pipeline identifier. |
| `name` | string | Pipeline name. |

## Native endpoint

Through the native Harness API, this operation is `GET /v1/orgs/:orgIdentifier/projects/:projectIdentifier/pipelines` (base URL `https://app.harness.io/gateway`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pipelines.md) for the provider-specific parameters and requirements.

