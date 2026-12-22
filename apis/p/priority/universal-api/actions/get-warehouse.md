# Priority: Get Warehouse

Retrieves a warehouse from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-warehouse/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-warehouse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "warhsName": "Ava Chen",
    "locName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-warehouse/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "warhsName": "Ava Chen",
      "locName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `warhsName` | string | yes | Priority warehouse name key. |
| `locName` | string | yes | Priority warehouse location key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "COUNTRYNAME": "Ava Chen",
      "LOCNAME": "Ava Chen",
      "TYPE": "string",
      "WARHSDES": "string",
      "WARHSNAME": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `COUNTRYNAME` | string |  |
| `LOCNAME` | string |  |
| `TYPE` | string |  |
| `WARHSDES` | string |  |
| `WARHSNAME` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /WAREHOUSES(WARHSNAME=':warhsName',LOCNAME=':locName')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-warehouse.md) for the provider-specific parameters and requirements.

