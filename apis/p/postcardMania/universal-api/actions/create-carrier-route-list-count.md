# PostcardMania: Create Carrier Route List Count

Creates a carrier route list count in PostcardMania.

```
POST https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/create-carrier-route-list-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostcardMania `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/create-carrier-route-list-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/create-carrier-route-list-count/run', {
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
| `breakdownType` | string | no | One of ZipCode, ZipCrrt, or Gender. |
| `carrierRoutes[]` | array<string> | no | Array of carrier route strings like 33602:C001. |
| `demographics[]` | array<object> | no | Array of demographic filter objects. Use an empty array for no filters. |
| `listType` | string | no | PostcardMania list type key such as IRL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "breakdown": [
        {}
      ],
      "listCountID": 1,
      "recordCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `breakdown` | array<object> | Breakdown buckets returned by PCM. |
| `listCountID` | number | PostcardMania list count identifier. |
| `recordCount` | number | Total matching records. |

## Native endpoint

Through the native PostcardMania API, this operation is `POST /list/count/carrier-route` (base URL `https://v3.pcmintegrations.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-carrier-route-list-count.md) for the provider-specific parameters and requirements.

