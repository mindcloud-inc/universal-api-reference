# Caltrain: List Nearby Stops

Finds Caltrain stops near a location.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-nearby-stops/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-nearby-stops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "longitude": "-122.392492",
    "latitude": "37.756972",
    "radius": "0.1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/list-nearby-stops/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "longitude": "-122.392492",
      "latitude": "37.756972",
      "radius": "0.1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `longitude` | number | yes | Longitude near the target stop search area. Example: `-122.392492`. |
| `latitude` | number | yes | Latitude near the target stop search area. Example: `37.756972`. |
| `radius` | number | yes | Search radius in miles. Example: `0.1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldAgencyId": [
        {
          "value": "string"
        }
      ],
      "fieldDirections": [
        {
          "targetId": "string",
          "targetRevisionId": "string"
        }
      ],
      "fieldImage": [
        {
          "targetId": "string"
        }
      ],
      "fieldLocation": [
        {
          "bottom": 1,
          "geohash": "string",
          "geoType": "string",
          "lat": 1,
          "latlon": "string",
          "left": 1,
          "lon": 1,
          "right": 1,
          "top": 1,
          "value": "string"
        }
      ],
      "fieldLocationType": [
        {
          "value": "string"
        }
      ],
      "fieldServicedRoutes": [
        {
          "fieldAgencyId": [
            {
              "value": "string"
            }
          ],
          "fieldRouteId": [
            {
              "value": "string"
            }
          ],
          "fieldRouteShortName": [
            {
              "value": "Ava Chen"
            }
          ],
          "fieldSchedule": [
            {
              "targetId": "string"
            }
          ],
          "fieldTransitConnections": [
            {
              "targetId": "string",
              "targetRevisionId": "string"
            }
          ],
          "nid": [
            {
              "value": "string"
            }
          ],
          "path": [
            {
              "alias": "string",
              "langcode": "string",
              "pid": "string"
            }
          ],
          "title": [
            {
              "value": "string"
            }
          ],
          "type": [
            {
              "targetId": "string"
            }
          ]
        }
      ],
      "fieldStopId": [
        {
          "value": "string"
        }
      ],
      "fieldZoneId": [
        {
          "value": "string"
        }
      ],
      "nid": [
        {
          "value": "string"
        }
      ],
      "path": [
        {
          "alias": "string",
          "langcode": "string",
          "pid": "string"
        }
      ],
      "title": [
        {
          "value": "string"
        }
      ],
      "type": [
        {
          "targetId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldAgencyId[].value` | string |  |
| `fieldDirections[].targetId` | string |  |
| `fieldDirections[].targetRevisionId` | string |  |
| `fieldImage[].targetId` | string |  |
| `fieldLocation[].bottom` | number |  |
| `fieldLocation[].geohash` | string |  |
| `fieldLocation[].geoType` | string |  |
| `fieldLocation[].lat` | number |  |
| `fieldLocation[].latlon` | string |  |
| `fieldLocation[].left` | number |  |
| `fieldLocation[].lon` | number |  |
| `fieldLocation[].right` | number |  |
| `fieldLocation[].top` | number |  |
| `fieldLocation[].value` | string |  |
| `fieldLocationType[].value` | string |  |
| `fieldServicedRoutes[].fieldAgencyId[].value` | string |  |
| `fieldServicedRoutes[].fieldRouteId[].value` | string |  |
| `fieldServicedRoutes[].fieldRouteShortName[].value` | string |  |
| `fieldServicedRoutes[].fieldSchedule[].targetId` | string |  |
| `fieldServicedRoutes[].fieldTransitConnections[].targetId` | string |  |
| `fieldServicedRoutes[].fieldTransitConnections[].targetRevisionId` | string |  |
| `fieldServicedRoutes[].nid[].value` | string |  |
| `fieldServicedRoutes[].path[].alias` | string |  |
| `fieldServicedRoutes[].path[].langcode` | string |  |
| `fieldServicedRoutes[].path[].pid` | string |  |
| `fieldServicedRoutes[].title[].value` | string |  |
| `fieldServicedRoutes[].type[].targetId` | string |  |
| `fieldStopId[].value` | string |  |
| `fieldZoneId[].value` | string |  |
| `nid[].value` | string |  |
| `path[].alias` | string |  |
| `path[].langcode` | string |  |
| `path[].pid` | string |  |
| `title[].value` | string |  |
| `type[].targetId` | string |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /gtfs/stops/nearby/:longitude/:latitude/:radius` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nearby-stops.md) for the provider-specific parameters and requirements.

