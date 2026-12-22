# SeekTable: List Cubes

Retrieves cubes from your SeekTable account.

```
POST https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/list-cubes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeekTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/list-cubes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/list-cubes/run', {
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
      "CanAddReport": true,
      "CanDownloadDataFile": true,
      "CanEditSchema": true,
      "CanMoveReportUpstream": true,
      "CanSearch": true,
      "CanShareToTeam": true,
      "CreateDate": "2026-05-07T12:00:00.000Z",
      "Id": "string",
      "Name": "Ava Chen",
      "PivotFilterSuggestWithHint": true,
      "Shared": true,
      "SourceFile": "string",
      "SourceType": "string",
      "SourceTypeId": "string",
      "UpdateDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CanAddReport` | boolean |  |
| `CanDownloadDataFile` | boolean |  |
| `CanEditSchema` | boolean |  |
| `CanMoveReportUpstream` | boolean |  |
| `CanSearch` | boolean |  |
| `CanShareToTeam` | boolean |  |
| `CreateDate` | date |  |
| `Id` | string | GUID of the cube. |
| `Name` | string | Cube name. |
| `PivotFilterSuggestWithHint` | boolean |  |
| `Shared` | boolean |  |
| `SourceFile` | string | Original CSV source file name. |
| `SourceType` | string | Human-readable source type label. |
| `SourceTypeId` | string | Machine-readable source type identifier. |
| `UpdateDate` | date |  |

## Native endpoint

Through the native SeekTable API, this operation is `GET /api/cube` (base URL `https://www.seektable.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cubes.md) for the provider-specific parameters and requirements.

