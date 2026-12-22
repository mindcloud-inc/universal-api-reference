# Edusign: List Trainings

Retrieves trainings from Edusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-trainings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-trainings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edusign/actions/list-trainings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | string | yes | Query param for pagination, starts at page "0" and displays 50 trainings per page |
| `name` | string | no | Filter trainings based on their name |
| `date` | string | no | An array of two dates (start and end) to filter the dates of the training |
| `students` | string | no | Filter trainings based on an array of students ids enrolled in that training |
| `professors` | string | no | An array of professors IDs to filter the professors ids of the training |
| `archived` | string | no | Filters the archived status of the training |
| `creatorId` | string | no | An array of creator IDs to filter the creator of the training |
| `dateCreated` | string | no | An array of two dates (start and end) to filter the date created of the training |
| `dateUpdated` | string | no | An array of two dates (start and end) to filter the date updated of the training |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": [
        {
          "apiId": "string",
          "apiType": "string",
          "archived": true,
          "creatorId": "string",
          "dateCreated": "string",
          "dateUpdated": "string",
          "end": "string",
          "goals": "string",
          "id": "string",
          "name": "Ava Chen",
          "schoolId": "string",
          "start": "string",
          "tags": [
            "string"
          ]
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | array<object> |  |
| `result[].apiId` | string |  |
| `result[].apiType` | string |  |
| `result[].archived` | boolean |  |
| `result[].creatorId` | string |  |
| `result[].dateCreated` | string |  |
| `result[].dateUpdated` | string |  |
| `result[].end` | string |  |
| `result[].goals` | string |  |
| `result[].id` | string |  |
| `result[].name` | string |  |
| `result[].schoolId` | string |  |
| `result[].start` | string |  |
| `result[].tags` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native Edusign API, this operation is `GET /v1/trainings/` (base URL `https://ext.edusign.fr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-trainings.md) for the provider-specific parameters and requirements.

