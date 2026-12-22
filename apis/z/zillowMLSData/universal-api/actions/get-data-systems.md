# Zillow MLS Data: Get data systems

Retrieves data systems from Zillow MLS Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-data-systems/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zillow MLS Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-data-systems/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zillowMLSData/actions/get-data-systems/run', {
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
      "DataDictionaryVersion": "string",
      "DateTimeStamp": "2026-05-07T12:00:00.000Z",
      "ID": "string",
      "Name": "Ava Chen",
      "Resources": [
        {}
      ],
      "ServiceURI": "string",
      "TransportVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DataDictionaryVersion` | string | RESO data dictionary version. |
| `DateTimeStamp` | date | Timestamp for the current data-system snapshot. |
| `ID` | string | Unique data-system identifier. |
| `Name` | string | Data system name. |
| `Resources` | array<object> | Resources exposed by the data system. |
| `ServiceURI` | string | Base service URI for the data system. |
| `TransportVersion` | string | Transport version. |

## Native endpoint

Through the native Zillow MLS Data API, this operation is `GET /OData/DataSystem` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-systems.md) for the provider-specific parameters and requirements.

