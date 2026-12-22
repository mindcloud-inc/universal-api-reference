# <img src="https://images.mindcloud.co/apps/icons/geocodio_1776256301835.png" alt="Geocodio logo" width="28" height="28"> Geocodio: Universal API

Geocodio provides geocoding, reverse geocoding, data append, list geocoding, and distance APIs for addresses and coordinates in the United States, Canada, and Mexico.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/geocodio/latest
- **Category:** Support / Field Service
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.geocod.io/
- **Vendor API docs:** https://www.geocod.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Geocode Address](actions/geocode-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/geocode-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "1109 N Highland St, Arlington VA"
  }
}'
```

## Actions (16)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Geocode Addresses](actions/batch-geocode-addresses.md) | read | Retrieves geocoding results from Geocodio for multiple addresses. |
| [Batch Reverse Geocode Coordinates](actions/batch-reverse-geocode-coordinates.md) | read | Retrieves address details from Geocodio for multiple coordinates. |
| [Geocode Address](actions/geocode-address.md) | read | Retrieves geocoding results from Geocodio for one address. |
| [Reverse Geocode Coordinate](actions/reverse-geocode-coordinate.md) | read | Retrieves address details from Geocodio for one coordinate. |

### Distance

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Distance From Origin](actions/calculate-distance-from-origin.md) | read | Retrieves distances from one origin in Geocodio. |

### Distance Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Distance Job](actions/create-distance-job.md) | create | Creates an asynchronous distance job in Geocodio. |
| [Delete Distance Job](actions/delete-distance-job.md) | delete | Deletes an asynchronous distance job from Geocodio. |
| [Get Distance Job](actions/get-distance-job.md) | read | Retrieves an asynchronous distance job from Geocodio. |
| [List Distance Jobs](actions/list-distance-jobs.md) | read | Retrieves asynchronous distance jobs from Geocodio. |

### Distance Job Results

| Action | Operation | Description |
| --- | --- | --- |
| [Download Distance Job Results](actions/download-distance-job-results.md) | read | Retrieves completed distance job results from Geocodio. |

### Distance Matrix

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Distance Matrix](actions/calculate-distance-matrix.md) | read | Retrieves a distance matrix from Geocodio. |

### Geocoding List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Geocoding List](actions/create-geocoding-list.md) | create | Creates a new geocoding list in Geocodio. |
| [Delete Geocoding List](actions/delete-geocoding-list.md) | delete | Deletes an existing geocoding list from Geocodio. |
| [Get Geocoding List](actions/get-geocoding-list.md) | read | Retrieves geocoding list status from Geocodio. |
| [List Geocoding Lists](actions/list-geocoding-lists.md) | read | Retrieves geocoding lists from Geocodio. |

### Geocoding List Results

| Action | Operation | Description |
| --- | --- | --- |
| [Download Geocoding List Results](actions/download-geocoding-list-results.md) | read | Retrieves completed geocoding list results from Geocodio. |

