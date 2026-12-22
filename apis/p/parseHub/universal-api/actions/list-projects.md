# ParseHub: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ParseHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/parseHub/actions/list-projects/run', {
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
| `limit` | number | no | Number of projects to return. ParseHub accepts values from 1 through 20. Default: `20`. |
| `offset` | number | no | Zero-based offset into the project list. Default: `0`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeOptions` | number | no | Set to 1 to include project options and webhook metadata in each result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "projects": [
        {
          "lastReadyRun": {
            "runToken": "string"
          },
          "lastRun": {
            "runToken": "string"
          },
          "mainSite": "string",
          "mainTemplate": "string",
          "optionsJson": "string",
          "title": "string",
          "token": "string"
        }
      ],
      "totalProjects": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projects` | array<object> | Projects in the current ParseHub account page. |
| `projects[].lastReadyRun.runToken` | string |  |
| `projects[].lastRun.runToken` | string |  |
| `projects[].mainSite` | string |  |
| `projects[].mainTemplate` | string |  |
| `projects[].optionsJson` | string |  |
| `projects[].title` | string |  |
| `projects[].token` | string |  |
| `totalProjects` | number | Total number of projects in the account. |

## Native endpoint

Through the native ParseHub API, this operation is `GET /projects` (base URL `https://www.parsehub.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

