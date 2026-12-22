# <img src="https://images.mindcloud.co/apps/icons/nps-icon_1777558702382.png" alt="National Park Service logo" width="28" height="28"> National Park Service: Universal API

Access authoritative National Park Service data and content about parks, alerts, campgrounds, visitor centers, events, articles, media, and trip-planning resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nationalParkService/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nps.gov/subjects/developer/
- **Vendor API docs:** https://www.nps.gov/subjects/developer/api-documentation.htm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Parks](actions/list-parks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-parks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from National Park Service. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alerts from National Park Service. |

### Amenity

| Action | Operation | Description |
| --- | --- | --- |
| [List Amenities](actions/list-amenities.md) | read | Retrieves amenities from National Park Service. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from National Park Service. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [List Audio](actions/list-audio.md) | read | Retrieves audio resources from National Park Service. |

### Campground

| Action | Operation | Description |
| --- | --- | --- |
| [List Campgrounds](actions/list-campgrounds.md) | read | Retrieves campgrounds from National Park Service. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from National Park Service. |

### Fee Or Pass

| Action | Operation | Description |
| --- | --- | --- |
| [List Fees And Passes](actions/list-fees-and-passes.md) | read | Retrieves fees and passes from National Park Service. |

### Gallery

| Action | Operation | Description |
| --- | --- | --- |
| [List Galleries](actions/list-galleries.md) | read | Retrieves galleries from National Park Service. |

### Gallery Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Gallery Assets](actions/list-gallery-assets.md) | read | Retrieves gallery assets from National Park Service. |

### Lesson Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Lesson Plans](actions/list-lesson-plans.md) | read | Retrieves lesson plans from National Park Service. |

### News Release

| Action | Operation | Description |
| --- | --- | --- |
| [List News Releases](actions/list-news-releases.md) | read | Retrieves news releases from National Park Service. |

### Park

| Action | Operation | Description |
| --- | --- | --- |
| [List Parks](actions/list-parks.md) | read | Retrieves parks from National Park Service. |

### Parking Lot

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Lots](actions/list-parking-lots.md) | read | Retrieves parking lots from National Park Service. |

### Passport Stamp Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Passport Stamp Locations](actions/list-passport-stamp-locations.md) | read | Retrieves passport stamp locations from National Park Service. |

### Person Article

| Action | Operation | Description |
| --- | --- | --- |
| [List People](actions/list-people.md) | read | Retrieves people from National Park Service. |

### Place Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Places](actions/list-places.md) | read | Retrieves places from National Park Service. |

### Road Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Road Events](actions/list-road-events.md) | read | Retrieves road events from National Park Service. |

### Thing To Do

| Action | Operation | Description |
| --- | --- | --- |
| [List Things To Do](actions/list-things-to-do.md) | read | Retrieves things to do from National Park Service. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from National Park Service. |

### Tour

| Action | Operation | Description |
| --- | --- | --- |
| [List Tours](actions/list-tours.md) | read | Retrieves tours from National Park Service. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from National Park Service. |

### Visitor Center

| Action | Operation | Description |
| --- | --- | --- |
| [List Visitor Centers](actions/list-visitor-centers.md) | read | Retrieves visitor centers from National Park Service. |

### Webcam

| Action | Operation | Description |
| --- | --- | --- |
| [List Webcams](actions/list-webcams.md) | read | Retrieves webcams from National Park Service. |

