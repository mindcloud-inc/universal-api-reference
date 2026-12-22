# <img src="https://images.mindcloud.co/apps/icons/graph-hopper_1776265904633.png" alt="GraphHopper logo" width="28" height="28"> GraphHopper: Universal API

Routing, geocoding, map matching, matrix, isochrone, route optimization, clustering, and custom profile APIs from GraphHopper.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/graphHopper/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.graphhopper.com/
- **Vendor API docs:** https://docs.graphhopper.com/openapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Geocode Location](actions/get-geocode.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphHopper/actions/get-geocode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Cluster Solution

| Action | Operation | Description |
| --- | --- | --- |
| [Solve Clustering Problem](actions/solve-clustering-problem.md) | read | Solves a clustering problem in GraphHopper. |

### Clustering Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Clustering Job](actions/submit-clustering-job.md) | create | Submits a clustering job in GraphHopper. |

### Clustering Solution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Clustering Solution](actions/get-clustering-solution.md) | read | Retrieves a clustering solution from GraphHopper. |

### Custom Profile Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Custom Profile Creation Job](actions/submit-custom-profile-creation-job.md) | create | Submits a custom profile creation job in GraphHopper. |

### Custom Profile Job Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Profile Creation Result](actions/get-custom-profile-creation-result.md) | read | Retrieves a custom profile creation result from GraphHopper. |

### Custom Routing Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Routing Profile](actions/create-custom-routing-profile.md) | create | Creates a custom routing profile in GraphHopper. |
| [Delete Custom Routing Profile](actions/delete-custom-routing-profile.md) | delete | Deletes a custom routing profile from GraphHopper. |
| [List Custom Routing Profiles](actions/list-custom-routing-profiles.md) | read | Retrieves custom routing profiles from GraphHopper. |

### Geocode Result

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode Location](actions/get-geocode.md) | read | Retrieves geocoding results for a query in GraphHopper. |

### Isochrone

| Action | Operation | Description |
| --- | --- | --- |
| [Compute Isochrone](actions/compute-isochrone.md) | read | Computes an isochrone map in GraphHopper. |

### Matched Route

| Action | Operation | Description |
| --- | --- | --- |
| [Match GPX Trace](actions/match-gpx-trace.md) | read | Matches a GPX trace in GraphHopper. |

### Matrix

| Action | Operation | Description |
| --- | --- | --- |
| [Compute Matrix](actions/compute-matrix.md) | read | Computes a route matrix in GraphHopper. |

### Matrix Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Matrix Job](actions/submit-matrix-job.md) | create | Submits a matrix job in GraphHopper. |

### Matrix Job Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Matrix Job Result](actions/get-matrix-job-result.md) | read | Retrieves a matrix job result from GraphHopper. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Route](actions/calculate-route.md) | read | Calculates a route between points in GraphHopper. |

### Route Optimization

| Action | Operation | Description |
| --- | --- | --- |
| [Solve Route Optimization Problem](actions/solve-route-optimization-problem.md) | read | Solves a route optimization problem in GraphHopper. |

### Route Optimization Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Route Optimization Job](actions/submit-route-optimization-job.md) | create | Submits a route optimization job in GraphHopper. |

### Route Optimization Solution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route Optimization Solution](actions/get-route-optimization-solution.md) | read | Retrieves a route optimization solution from GraphHopper. |

