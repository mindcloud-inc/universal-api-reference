# Go4Clients: Get Group

Retrieves a contact group from Go4Clients.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "69dd261660452b001d83ad4b"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "69dd261660452b001d83ad4b"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | Group ID to retrieve. Example: `69dd261660452b001d83ad4b`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "filterParameters": [
        {
          "canonicalFilterClass": "string",
          "filterClass": "string",
          "key": "string",
          "type": "string",
          "value": "string"
        }
      ],
      "groupName": "Ava Chen",
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "organizationId": "string",
      "organizationName": "Ava Chen",
      "showFilterParameters": [
        {
          "canonicalFilterClass": "string",
          "filterClass": "string",
          "key": "string",
          "type": "string",
          "value": "string"
        }
      ],
      "source": "string",
      "userId": "string",
      "userName": "Ava Chen",
      "whitelabelId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `createdOn` | date |  |
| `filterParameters[].canonicalFilterClass` | string |  |
| `filterParameters[].filterClass` | string |  |
| `filterParameters[].key` | string |  |
| `filterParameters[].type` | string |  |
| `filterParameters[].value` | string |  |
| `groupName` | string |  |
| `lastUpdate` | date |  |
| `organizationId` | string |  |
| `organizationName` | string |  |
| `showFilterParameters[].canonicalFilterClass` | string |  |
| `showFilterParameters[].filterClass` | string |  |
| `showFilterParameters[].key` | string |  |
| `showFilterParameters[].type` | string |  |
| `showFilterParameters[].value` | string |  |
| `source` | string |  |
| `userId` | string |  |
| `userName` | string |  |
| `whitelabelId` | string |  |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/groupscontacts/groups/v1.0/{{groupId}}` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

