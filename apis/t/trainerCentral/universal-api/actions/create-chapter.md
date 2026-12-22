# TrainerCentral: Create Chapter

Creates a new chapter in TrainerCentral.

```
POST https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/create-chapter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrainerCentral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/create-chapter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "section.courseId": "string",
    "section.name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trainerCentral/actions/create-chapter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "section.courseId": "string",
      "section.name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `section.courseId` | string | yes | The course ID the chapter belongs to. |
| `section.name` | string | yes | The chapter name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdBy": "string",
      "createdTime": "string",
      "id": "string",
      "lastUpdatedBy": "string",
      "lastUpdatedTime": "string",
      "sectionId": "string",
      "sectionIndex": "string",
      "sectionName": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string |  |
| `createdTime` | string |  |
| `id` | string |  |
| `lastUpdatedBy` | string |  |
| `lastUpdatedTime` | string |  |
| `sectionId` | string |  |
| `sectionIndex` | string |  |
| `sectionName` | string |  |
| `status` | string |  |

## Native endpoint

Through the native TrainerCentral API, this operation is `POST /sections.json` (base URL `{{credentials.academyUrl}}/api/v4/{{credentials.orgId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-chapter.md) for the provider-specific parameters and requirements.

