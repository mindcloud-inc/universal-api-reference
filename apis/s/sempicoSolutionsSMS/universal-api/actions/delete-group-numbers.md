# Sempico Solutions SMS: Delete Group Numbers



```
POST https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-group-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sempico Solutions SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-group-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id_group": 1,
    "numbers[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-group-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id_group": 1,
      "numbers[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id_group` | number | yes | Group ID to remove numbers from. |
| `numbers[]` | array<string> | yes | Phone numbers to remove from the group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupDetails": {
        "deletedPhone": 1,
        "id_group": 1,
        "name_group": "Ava Chen"
      },
      "list": {
        "mcc": 1,
        "mnc": 1,
        "name": "Ava Chen",
        "phone": "string",
        "surname": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupDetails.deletedPhone` | number | Number of deleted phone records. |
| `groupDetails.id_group` | number | Group ID. |
| `groupDetails.name_group` | string | Group name. |
| `list` | array<object> | Deleted phone records. |
| `list.mcc` | number | Mobile country code. |
| `list.mnc` | number | Mobile network code. |
| `list.name` | string | Contact first name. |
| `list.phone` | string | Deleted phone number. |
| `list.surname` | string | Contact surname. |

## Native endpoint

Through the native Sempico Solutions SMS API, this operation is `POST /group-number-delete` (base URL `https://restapi.sempico.solutions/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-group-numbers.md) for the provider-specific parameters and requirements.

