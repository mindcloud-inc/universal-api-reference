# Kite Suite: Get Release by project Id



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-release-by-project-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-release-by-project-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-release-by-project-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createdBy": "string",
      "description": "string",
      "isTrashed": true,
      "manager": "string",
      "projectID": "string",
      "releaseDate": "string",
      "resources": [
        "string"
      ],
      "startDate": "string",
      "status": "string",
      "tasks": [
        "string"
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the Release |
| `createdBy` | string | creator of the this Release |
| `description` | string |  |
| `isTrashed` | boolean | trash status of this Release |
| `manager` | string | manager of the this Release |
| `projectID` | string | project ID of Release |
| `releaseDate` | string |  |
| `resources` | array |  |
| `startDate` | string |  |
| `status` | string |  |
| `tasks` | array |  |
| `title` | string | title of Release |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/release/project/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-release-by-project-id.md) for the provider-specific parameters and requirements.

