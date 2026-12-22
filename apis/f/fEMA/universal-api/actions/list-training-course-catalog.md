# FEMA: List Training Course Catalog

Retrieves FEMA training course catalog entries.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-training-course-catalog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-training-course-catalog/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-training-course-catalog/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "courseAcronym": "string",
      "courseActive": true,
      "courseCatalogNumber": "string",
      "courseCEUType": "string",
      "courseContactHours": 1,
      "courseContinuingEdCredits": "string",
      "courseDeliveryMethods": "string",
      "courseDescription": "string",
      "courseDurationDays": 1,
      "courseDurationHours": 1,
      "courseID": "string",
      "courseLevel": "string",
      "courseRequiredPrereqs": "string",
      "courseTitle": "string",
      "courseTrainingProviders": "string",
      "courseVersion": "string",
      "dataSource": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `courseAcronym` | string |  |
| `courseActive` | boolean |  |
| `courseCatalogNumber` | string |  |
| `courseCEUType` | string |  |
| `courseContactHours` | number |  |
| `courseContinuingEdCredits` | string |  |
| `courseDeliveryMethods` | string |  |
| `courseDescription` | string |  |
| `courseDurationDays` | number |  |
| `courseDurationHours` | number |  |
| `courseID` | string |  |
| `courseLevel` | string |  |
| `courseRequiredPrereqs` | string |  |
| `courseTitle` | string |  |
| `courseTrainingProviders` | string |  |
| `courseVersion` | string |  |
| `dataSource` | string |  |
| `id` | string |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/TrainingCourseCatalog` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-training-course-catalog.md) for the provider-specific parameters and requirements.

