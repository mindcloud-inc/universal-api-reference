# Postalytics: Get Suppression List

Retrieves a suppression list from Postalytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/get-suppression-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postalytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/get-suppression-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "7654"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postalytics/actions/get-suppression-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "7654"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Suppression list ID. Example: `7654`. |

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

Through the native Postalytics API, this operation is `GET /api/v1/lists/suppression/:id` (base URL `https://api.postalytics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-suppression-list.md) for the provider-specific parameters and requirements.

