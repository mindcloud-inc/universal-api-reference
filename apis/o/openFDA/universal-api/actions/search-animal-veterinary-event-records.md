# OpenFDA: Search Animal Veterinary Event Records

Finds animal veterinary event records in OpenFDA.

```
POST https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/search-animal-veterinary-event-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenFDA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/search-animal-veterinary-event-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFDA/actions/search-animal-veterinary-event-records/run', {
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
      "meta": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | OpenFDA response metadata including query result counts and disclaimer links. |
| `results` | array<object> | OpenFDA records returned by the dataset endpoint. |

## Native endpoint

Through the native OpenFDA API, this operation is `GET /animalandveterinary/event.json` (base URL `https://api.fda.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-animal-veterinary-event-records.md) for the provider-specific parameters and requirements.

