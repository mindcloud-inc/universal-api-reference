# DoneDone: List Workflows

Retrieves workflows from DoneDone.

```
POST https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DoneDone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | DoneDone account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "entityTypeID": 1,
      "id": 1,
      "isEditable": true,
      "isPublished": true,
      "listStatuses": [
        {
          "color": "string",
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `entityTypeID` | number |  |
| `id` | number |  |
| `isEditable` | boolean |  |
| `isPublished` | boolean |  |
| `listStatuses[].color` | string |  |
| `listStatuses[].id` | number |  |
| `listStatuses[].name` | string |  |
| `name` | string |  |

## Native endpoint

Through the native DoneDone API, this operation is `GET /:account_id/workflows/for-selection` (base URL `https://2.donedone.com/public-api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflows.md) for the provider-specific parameters and requirements.

