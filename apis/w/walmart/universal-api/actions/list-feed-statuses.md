# Walmart: List Feed Statuses

Returns the feed statuses for all the specified Feed IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-feed-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-feed-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-feed-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedId` | string | no | Unique ID returned by a bulk request. Used to track a Feed file. |
| `feedType` | list<string> | no | Define a type of feed to retrieve. #### Market Availability Feed types are specific to each market. These examples are not an exhaustive list. - *__Global__*: `MP_MAINTENANCE`, `MP_ITEM_MATCH`, `LAGTIME` - *__US, CA, MX__*: `MP_INVENTORY`, `SKU_TEMPLATE_MAP` - *__CA, MX, CL__*: `MP_ITEM_INTL` - *__US Only__*: `MP_ITEM`, `MP_WFS_ITEM`, `WALMART_FUNDED_INCENTIVES_ENROLLMENT`, `INCENTIVE_ENROLLMENT`, `PRICE_AND_PROMOTION`, `OMNI_WFS`, `RETIRE_ITEM`, `SHIPPING_OVERRIDES`, `FITMENT_ACES`, `FITMENT_PIES`, `SPLIT_AND_MERGE` - *__CA, MX__*: `OMNI_WFSSETUP`, `OMNI_WFSCONVERT` |
| `feedStatus` | list<string> | no | Status of the feed. Allowed: - RECEIVED - INPROGRESS - PROCESSED - ERROR |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelType": "string",
      "feedDate": 1,
      "feedId": "string",
      "feedSource": "string",
      "feedStatus": "string",
      "feedType": "string",
      "fileName": "Ava Chen",
      "itemDataErrorCount": 1,
      "itemsFailed": 1,
      "itemsProcessing": 1,
      "itemsReceived": 1,
      "itemsSucceeded": 1,
      "itemSystemErrorCount": 1,
      "itemTimeoutErrorCount": 1,
      "modifiedDtm": 1,
      "orgId": "string",
      "partnerId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelType` | string |  |
| `feedDate` | number |  |
| `feedId` | string |  |
| `feedSource` | string |  |
| `feedStatus` | string |  |
| `feedType` | string |  |
| `fileName` | string |  |
| `itemDataErrorCount` | number |  |
| `itemsFailed` | number |  |
| `itemsProcessing` | number |  |
| `itemsReceived` | number |  |
| `itemsSucceeded` | number |  |
| `itemSystemErrorCount` | number |  |
| `itemTimeoutErrorCount` | number |  |
| `modifiedDtm` | number |  |
| `orgId` | string |  |
| `partnerId` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/feeds` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-feed-statuses.md) for the provider-specific parameters and requirements.

