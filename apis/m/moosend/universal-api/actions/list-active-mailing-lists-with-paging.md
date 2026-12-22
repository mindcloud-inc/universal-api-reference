# Moosend: List Active Mailing Lists With Paging

Retrieves active mailing lists from Moosend with paging.

```
POST https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-active-mailing-lists-with-paging/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moosend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-active-mailing-lists-with-paging/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moosend/actions/list-active-mailing-lists-with-paging/run', {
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
| `page` | number | no | The page that you want to get. |
| `pageSize` | number | no | The number of email lists per page. |
| `sortBy` | string | no | The name of the email list property to sort results by. Possible values: Name , Subject , Status , DeliveredOn , and CreatedOn (Default). |
| `sortMethod` | string | no | Specifies the method to sort results. Possible values: DESC for descending and ASC (Default) for ascending. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeMemberCount": 1,
      "bouncedMemberCount": 1,
      "createdBy": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "customFieldsDefinition": [
        {}
      ],
      "id": "string",
      "importOperation": {},
      "name": "Ava Chen",
      "preferences": {},
      "removedMemberCount": 1,
      "status": 1,
      "unsubscribedMemberCount": 1,
      "updatedBy": "string",
      "updatedOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeMemberCount` | number |  |
| `bouncedMemberCount` | number |  |
| `createdBy` | string |  |
| `createdOn` | date |  |
| `customFieldsDefinition` | array<object> |  |
| `id` | string |  |
| `importOperation` | object |  |
| `name` | string |  |
| `preferences` | object |  |
| `removedMemberCount` | number |  |
| `status` | number |  |
| `unsubscribedMemberCount` | number |  |
| `updatedBy` | string |  |
| `updatedOn` | date |  |

## Native endpoint

Through the native Moosend API, this operation is `GET /lists/{{Page}}/{{PageSize}}.json` (base URL `https://api.moosend.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-mailing-lists-with-paging.md) for the provider-specific parameters and requirements.

