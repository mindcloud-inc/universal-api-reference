# Shortcut: Update Project



```
POST https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/update-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shortcut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/update-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectPublicId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortcut/actions/update-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectPublicId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectPublicId` | number | yes |  |
| `name` | string | no |  |
| `teamId` | number | no |  |
| `description` | string | no |  |
| `color` | string | no |  |
| `archived` | boolean | no |  |
| `abbreviation` | string | no |  |
| `daysToThermometer` | number | no |  |
| `showThermometer` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abbreviation": "string",
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "entityType": "string",
      "id": 1,
      "name": "Ava Chen",
      "startTime": "2026-05-07T12:00:00.000Z",
      "teamId": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workflowId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abbreviation` | string |  |
| `archived` | boolean |  |
| `createdAt` | date |  |
| `description` | string |  |
| `entityType` | string |  |
| `id` | number |  |
| `name` | string |  |
| `startTime` | date |  |
| `teamId` | number |  |
| `updatedAt` | date |  |
| `workflowId` | number |  |

## Native endpoint

Through the native Shortcut API, this operation is `PUT /projects/:projectPublicId` (base URL `https://api.app.shortcut.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project.md) for the provider-specific parameters and requirements.

