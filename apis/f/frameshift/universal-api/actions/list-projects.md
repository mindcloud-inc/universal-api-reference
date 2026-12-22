# Frameshift: List Projects

Retrieves a list of projects from Frameshift.

```
POST https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frameshift `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frameshift/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | The project name to fuzzy search for |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "attributes": {
            "reference": "string",
            "referenceOrganism": "string"
          },
          "collaboratorCount": 1,
          "createdAt": "string",
          "description": "string",
          "id": 1,
          "isCollection": true,
          "isStarred": {},
          "isTemplate": true,
          "lastAccessed": {},
          "name": "Ava Chen",
          "nickname": {},
          "phiName": {},
          "primarySampleId": {},
          "privacyLevel": "string",
          "reference": "string",
          "roleTypeAccessLevel": 1,
          "roleTypeDisplayName": "Ava Chen",
          "sampleCount": 1,
          "taskCount": 1,
          "uid": "string",
          "updatedAt": "string",
          "variantCount": 1
        }
      ],
      "strictSearch": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data[].attributes.reference` | string |  |
| `data[].attributes.referenceOrganism` | string |  |
| `data[].collaboratorCount` | number |  |
| `data[].createdAt` | string |  |
| `data[].description` | string |  |
| `data[].id` | number |  |
| `data[].isCollection` | boolean |  |
| `data[].isStarred` | object |  |
| `data[].isTemplate` | boolean |  |
| `data[].lastAccessed` | object |  |
| `data[].name` | string |  |
| `data[].nickname` | object |  |
| `data[].phiName` | object |  |
| `data[].primarySampleId` | object |  |
| `data[].privacyLevel` | string |  |
| `data[].reference` | string |  |
| `data[].roleTypeAccessLevel` | number |  |
| `data[].roleTypeDisplayName` | string |  |
| `data[].sampleCount` | number |  |
| `data[].taskCount` | number |  |
| `data[].uid` | string |  |
| `data[].updatedAt` | string |  |
| `data[].variantCount` | number |  |
| `strictSearch` | boolean |  |

## Native endpoint

Through the native Frameshift API, this operation is `GET /v1/projects` (base URL `https://mosaic.frameshift.io/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

