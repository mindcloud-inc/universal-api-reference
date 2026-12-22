# Postalytics: List Suppression Lists

Retrieves suppression lists from Postalytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/list-suppression-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postalytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/list-suppression-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/list-suppression-lists/run', {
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
| `id` | number | no | Suppression list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Country": "string",
      "CreationDate": "string",
      "Id": 1,
      "Name": "Ava Chen",
      "Total": 1,
      "Type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Country` | string | List country. |
| `CreationDate` | string | Creation timestamp. |
| `Id` | number | Suppression list ID. |
| `Name` | string | Suppression list name. |
| `Total` | number | Suppressed contact count. |
| `Type` | string | Suppression list type. |

## Native endpoint

Through the native Postalytics API, this operation is `GET /api/v1/lists/suppression` (base URL `https://api.postalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-suppression-lists.md) for the provider-specific parameters and requirements.

