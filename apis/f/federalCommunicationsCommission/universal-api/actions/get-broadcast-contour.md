# Federal Communications Commission: Get Broadcast Contour

Retrieves FCC broadcast contour data by service and identifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-broadcast-contour/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Federal Communications Commission `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-broadcast-contour/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/federalCommunicationsCommission/actions/get-broadcast-contour/run', {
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
| `format` | string | no | Response format. FCC documents json, jsonp, shp, kml, gml, csv. Use json for normal API runs. |
| `idType` | string | no | Identifier type. Valid values include facilityid, callsign, filenumber, applicationid, antennaid. |
| `idValue` | string | no | Identifier value for the selected ID type. |
| `serviceType` | string | no | Contour service type. Valid values documented by FCC: tv, fm, am. |
| `stationClass` | string | no | AM-only station class; ignored for TV and FM. |
| `timePeriod` | string | no | AM-only time period; FCC currently documents day. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features` | array<object> | Contour GeoJSON features. |
| `type` | string | GeoJSON object type. |

## Native endpoint

Through the native Federal Communications Commission API, this operation is `GET /api/contour/{serviceType}/{idType}/{idValue}.{format}` (base URL `https://publicfiles.fcc.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-broadcast-contour.md) for the provider-specific parameters and requirements.

