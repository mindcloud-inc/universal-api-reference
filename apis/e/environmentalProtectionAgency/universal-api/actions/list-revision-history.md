# Environmental Protection Agency: List Revision History

Retrieves revision history from EPA AQS.

```
POST https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-revision-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Environmental Protection Agency `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-revision-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-revision-history/run', {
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
      "description": "string",
      "effected_component": "string",
      "effective_date": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Revision description. |
| `effected_component` | string | EPA component affected by the revision. |
| `effective_date` | date | Date the revision took effect. |
| `title` | string | Revision title. |

## Native endpoint

Through the native Environmental Protection Agency API, this operation is `GET /metaData/revisionHistory` (base URL `https://aqs.epa.gov/data/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-revision-history.md) for the provider-specific parameters and requirements.

