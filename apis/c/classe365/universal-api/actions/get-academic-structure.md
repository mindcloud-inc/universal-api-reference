# Classe365: Get Academic Structure

Retrieves the academic structure from Classe365.

```
POST https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-structure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Classe365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-structure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classe365/actions/get-academic-structure/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "classId": "string",
      "className": "Ava Chen",
      "departmentId": 1,
      "departmentName": "Ava Chen",
      "sectionId": 1,
      "sectionName": "Ava Chen",
      "subjectId": 1,
      "subjectName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classId` | string |  |
| `className` | string |  |
| `departmentId` | number |  |
| `departmentName` | string |  |
| `sectionId` | number |  |
| `sectionName` | string |  |
| `subjectId` | number |  |
| `subjectName` | string |  |

## Native endpoint

Through the native Classe365 API, this operation is `GET /rest/getAcademicDataForAll` (base URL `https://{{credentials.username}}.classe365.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-academic-structure.md) for the provider-specific parameters and requirements.

