# <img src="https://images.mindcloud.co/apps/icons/one-map-sg_1776966513724.png" alt="OneMap SG logo" width="28" height="28"> OneMap SG: Universal API

Search Singapore addresses, routes, planning areas, transport stops, themes, and static maps with the official OneMap API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneMapSG/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.onemap.gov.sg/
- **Vendor API docs:** https://www.onemap.gov.sg/apidocs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Theme Status](actions/check-theme-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/check-theme-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryName": "kindergartens",
    "dateTime": "2023-06-15T16:00:00.000Z"
  }
}'
```

## Actions (24)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Token](actions/get-auth-token.md) | create | Creates an authentication token in OneMap SG. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Reverse Geocode (Latitude and Longitude)](actions/reverse-geocode-lat-lng.md) | read | Retrieves an address from OneMap SG by latitude and longitude. |
| [Reverse Geocode (SVY21 Coordinates)](actions/reverse-geocode-svy21.md) | read | Retrieves an address from OneMap SG by SVY21 coordinates. |

### Bus Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nearest Bus Stops](actions/get-nearest-bus-stops.md) | read | Retrieves nearest bus stops from OneMap SG. |

### Coordinate

| Action | Operation | Description |
| --- | --- | --- |
| [Convert SVY21 to EPSG:3857](actions/convert3414-to3857.md) | read | Converts SVY21 coordinates to EPSG:3857 in OneMap SG. |
| [Convert SVY21 to WGS84](actions/convert3414-to4326.md) | read | Converts SVY21 coordinates to WGS84 in OneMap SG. |
| [Convert EPSG:3857 to SVY21](actions/convert3857-to3414.md) | read | Converts EPSG:3857 coordinates to SVY21 in OneMap SG. |
| [Convert EPSG:3857 to WGS84](actions/convert3857-to4326.md) | read | Converts EPSG:3857 coordinates to WGS84 in OneMap SG. |
| [Convert WGS84 to SVY21](actions/convert4326-to3414.md) | read | Converts WGS84 coordinates to SVY21 in OneMap SG. |
| [Convert WGS84 to EPSG:3857](actions/convert4326-to3857.md) | read | Converts WGS84 coordinates to EPSG:3857 in OneMap SG. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Search Locations](actions/search-locations.md) | read | Finds locations in OneMap SG by search value. |

### Mrt Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nearest MRT Stops](actions/get-nearest-mrt-stops.md) | read | Retrieves nearest MRT stops from OneMap SG. |

### Planning Area

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Planning Areas](actions/get-all-planning-areas.md) | read | Retrieves all planning areas from OneMap SG. |
| [Get Planning Area by Coordinates](actions/get-planning-area-by-coordinates.md) | read | Retrieves a planning area from OneMap SG by coordinates. |
| [Get Planning Area Names](actions/get-planning-area-names.md) | read | Retrieves planning area names from OneMap SG. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Route (Barrier-Free)](actions/route-barrier-free.md) | read | Retrieves a barrier-free route from OneMap SG. |
| [Route (Public Transport)](actions/route-public-transport.md) | read | Retrieves a public transport route from OneMap SG. |
| [Route (Walk, Drive, or Cycle)](actions/route-walk-drive-cycle.md) | read | Retrieves a walking, driving, or cycling route from OneMap SG. |

### Static Map

| Action | Operation | Description |
| --- | --- | --- |
| [Get Static Map](actions/get-static-map.md) | read | Retrieves a static map image from OneMap SG. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Themes Info](actions/get-all-themes-info.md) | read | Retrieves information about all OneMap SG themes. |
| [Get Theme Info](actions/get-theme-info.md) | read | Retrieves information about a OneMap SG theme. |
| [Retrieve Theme](actions/retrieve-theme.md) | read | Retrieves theme data from OneMap SG. |
| [Retrieve Theme Within Extents](actions/retrieve-theme-within-extents.md) | read | Retrieves OneMap SG theme data within map extents. |

### Theme Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Theme Status](actions/check-theme-status.md) | read | Retrieves the status of a OneMap SG theme. |

