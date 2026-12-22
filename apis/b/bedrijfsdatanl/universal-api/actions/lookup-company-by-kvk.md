# Bedrijfsdata.nl: Lookup Company By KVK



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-company-by-kvk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-company-by-kvk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-company-by-kvk/run', {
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
| `coc` | string | no | Optional Dutch Chamber of Commerce number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companies": [
        {
          "active": 1,
          "address": "string",
          "changedDate": "2026-05-07T12:00:00.000Z",
          "changedTime": "2026-05-07T12:00:00.000Z",
          "city": "string",
          "coc": "string",
          "description": "string",
          "entity": "string",
          "entityCode": "string",
          "id": "string",
          "name": "Ava Chen",
          "postcode": "string",
          "sbi": "string",
          "type": "string",
          "vestiging": "string"
        }
      ],
      "creditsUsed": 1,
      "found": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companies[].active` | number |  |
| `companies[].address` | string |  |
| `companies[].changedDate` | date |  |
| `companies[].changedTime` | date |  |
| `companies[].city` | string |  |
| `companies[].coc` | string |  |
| `companies[].description` | string |  |
| `companies[].entity` | string |  |
| `companies[].entityCode` | string |  |
| `companies[].id` | string |  |
| `companies[].name` | string |  |
| `companies[].postcode` | string |  |
| `companies[].sbi` | string |  |
| `companies[].type` | string |  |
| `companies[].vestiging` | string |  |
| `creditsUsed` | number |  |
| `found` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /kvk` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-company-by-kvk.md) for the provider-specific parameters and requirements.

