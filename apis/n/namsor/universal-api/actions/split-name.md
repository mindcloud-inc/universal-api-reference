# Namsor: Split Name

Retrieves first and last name parts from a full name in Namsor.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/split-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/split-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nameFull": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/split-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nameFull": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nameFull` | string | yes | Full name input. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstLastName": {},
      "id": "string",
      "name": "Ava Chen",
      "nameParserType": "Ava Chen",
      "nameParserTypeAlt": "Ava Chen",
      "score": 1,
      "script": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstLastName` | object |  |
| `id` | string |  |
| `name` | string |  |
| `nameParserType` | string |  |
| `nameParserTypeAlt` | string |  |
| `score` | number |  |
| `script` | string |  |

## Native endpoint

Through the native Namsor API, this operation is `GET /api2/json/parseName/:nameFull` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/split-name.md) for the provider-specific parameters and requirements.

