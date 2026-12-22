# TalentHR: Get Directory Filters

Retrieves employee directory filters from TalentHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-directory-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-directory-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-directory-filters/run', {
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
      "departments": [
        {}
      ],
      "divisions": [
        {}
      ],
      "empState": [
        {}
      ],
      "locations": [
        {}
      ],
      "timeOffTypes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departments` | array<object> | Department filter options. |
| `divisions` | array<object> | Division filter options. |
| `empState` | array<object> | Employment status filter options. |
| `locations` | array<object> | Location filter options. |
| `timeOffTypes` | array<object> | Time off type filter options. |

## Native endpoint

Through the native TalentHR API, this operation is `GET /directory/filters` (base URL `https://pubapi.talenthr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-directory-filters.md) for the provider-specific parameters and requirements.

