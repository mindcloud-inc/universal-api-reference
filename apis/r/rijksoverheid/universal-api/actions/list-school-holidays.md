# Rijksoverheid: List School Holidays

Lists all school holidays from Rijksoverheid.

```
POST https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/list-school-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksoverheid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/list-school-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksoverheid/actions/list-school-holidays/run', {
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
      "authorities": [
        "string"
      ],
      "canonical": "string",
      "content": [
        {}
      ],
      "creators": [
        "string"
      ],
      "id": "string",
      "language": "string",
      "lastmodified": "2026-05-07T12:00:00.000Z",
      "license": "string",
      "location": "string",
      "notice": "string",
      "rightsholders": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authorities` | array<string> | Responsible government authority names. |
| `canonical` | string | Canonical Rijksoverheid page URL for the school-year holiday overview. |
| `content` | array<object> | School-year holiday content, including title, school year, and vacation periods. |
| `creators` | array<string> | Creator organization names. |
| `id` | string | Unique identifier for the school holiday data record. |
| `language` | string | Language tag for the response data. |
| `lastmodified` | date | Last modified timestamp for the record. |
| `license` | string | Reuse license for the data. |
| `location` | string | Geographic location for the data. |
| `notice` | string | Additional notice text from Rijksoverheid about advisory or compulsory dates. |
| `rightsholders` | array<string> | Organizations that hold or manage the rights. |
| `type` | string | Information type returned by Rijksoverheid. |

## Native endpoint

Through the native Rijksoverheid API, this operation is `GET /v1/infotypes/schoolholidays` (base URL `https://opendata.rijksoverheid.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-school-holidays.md) for the provider-specific parameters and requirements.

