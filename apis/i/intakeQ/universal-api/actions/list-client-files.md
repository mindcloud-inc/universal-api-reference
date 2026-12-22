# IntakeQ: List Client Files

Retrieves client files from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/list-client-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/list-client-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/list-client-files/run', {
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
      "contentType": "string",
      "dateCreated": 1,
      "fileName": "Ava Chen",
      "folderId": "string",
      "id": "string",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string |  |
| `dateCreated` | number |  |
| `fileName` | string |  |
| `folderId` | string |  |
| `id` | string |  |
| `size` | number |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /files` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-client-files.md) for the provider-specific parameters and requirements.

