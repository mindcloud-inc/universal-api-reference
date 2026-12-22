# CoachAccountable: List Agreements

Retrieves agreements from CoachAccountable.

```
POST https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-agreements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoachAccountable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-agreements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coachAccountable/actions/list-agreements/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | no | Filter to Agreements belonging to a specific client. |
| `title` | string | no | Filter Agreements by which title, prefixed. |
| `includeContent` | boolean | no | Set to true to include the full HTML content of the Agreements. Default: `false`. |
| `which` | list | no | Filter by Agreement status. One of: `A`, `B`, `O`. Default: `A`. |
| `dateFrom` | date | no | Set to restrict Agreements returned to those issued at or after the provided value. |
| `dateTo` | date | no | Set to restrict Agreements returned to those issued at or before the provided value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ClientID": 1,
      "content": "string",
      "dateAgreed": "2026-05-07T12:00:00.000Z",
      "dateIssued": "2026-05-07T12:00:00.000Z",
      "ID": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ClientID` | number |  |
| `content` | string |  |
| `dateAgreed` | date |  |
| `dateIssued` | date |  |
| `ID` | number |  |
| `title` | string |  |

## Native endpoint

Through the native CoachAccountable API, this operation is `POST /` (base URL `https://www.coachaccountable.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agreements.md) for the provider-specific parameters and requirements.

