# Document360: List Categories in Project Version



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-categories-in-project-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-categories-in-project-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectVersionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/list-categories-in-project-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectVersionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectVersionId` | string | yes |  |
| `excludeArticles` | boolean | no |  |
| `langCode` | string | no |  |
| `includeCategoryDescription` | boolean | no |  |
| `securityVisibility` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articles": [
        {}
      ],
      "categoryType": 1,
      "childCategories": [
        {}
      ],
      "contentType": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currentWorkflowStatusId": "string",
      "description": "string",
      "excludeFromExternalSearch": true,
      "hidden": true,
      "icon": "string",
      "id": "string",
      "languageCode": "string",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "order": 1,
      "parentCategoryId": "string",
      "projectVersionId": "string",
      "securityVisibility": 1,
      "slug": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articles` | array<object> |  |
| `categoryType` | number |  |
| `childCategories` | array<object> |  |
| `contentType` | number |  |
| `createdAt` | date |  |
| `currentWorkflowStatusId` | string |  |
| `description` | string |  |
| `excludeFromExternalSearch` | boolean |  |
| `hidden` | boolean |  |
| `icon` | string |  |
| `id` | string |  |
| `languageCode` | string |  |
| `modifiedAt` | date |  |
| `name` | string |  |
| `order` | number |  |
| `parentCategoryId` | string |  |
| `projectVersionId` | string |  |
| `securityVisibility` | number |  |
| `slug` | string |  |
| `status` | number |  |

## Native endpoint

Through the native Document360 API, this operation is `GET /v2/ProjectVersions/:projectVersionId/categories` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories-in-project-version.md) for the provider-specific parameters and requirements.

