# <img src="https://images.mindcloud.co/apps/icons/countly-logo_1776183491281.jpeg" alt="Countly logo" width="28" height="28"> Countly: Universal API

Countly is a product analytics and customer experience platform for querying apps, users, events, dashboards, funnels, campaigns, and operational analytics through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/countly/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://count.ly
- **Vendor API docs:** https://api.count.ly/reference/rest-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Analytics Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Dashboard](actions/get-analytics-dashboard.md) | read | Retrieves the analytics dashboard from Countly. |

### Analytics Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Events](actions/get-analytics-events.md) | read | Retrieves all analytics events from Countly. |

### Analytics Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Metric](actions/get-analytics-metric.md) | read | Retrieves an analytics metric from Countly. |

### App Version Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Versions Analytics](actions/get-app-versions-analytics.md) | read | Retrieves app version analytics from Countly. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Details](actions/get-app-details.md) | read | Retrieves application details from Countly. |
| [List Apps](actions/list-apps.md) | read | Retrieves all apps from Countly. |
| [List My Apps](actions/list-my-apps.md) | read | Retrieves the current user's apps from Countly. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves all campaigns from Countly. |

### Campaign Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Data](actions/get-campaign-data.md) | read | Retrieves all campaign data from Countly. |

### Carrier Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Carriers Analytics](actions/get-carriers-analytics.md) | read | Retrieves all carrier analytics from Countly. |

### City Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cities Analytics](actions/get-cities-analytics.md) | read | Retrieves all city analytics from Countly. |

### Country Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Countries](actions/get-analytics-countries.md) | read | Retrieves all country analytics from Countly. |

### Device Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Devices Analytics](actions/get-devices-analytics.md) | read | Retrieves all device analytics from Countly. |

### Device Detail Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Details Analytics](actions/get-device-details-analytics.md) | read | Retrieves device detail analytics from Countly. |

### Drill Bookmark

| Action | Operation | Description |
| --- | --- | --- |
| [List Drill Bookmarks](actions/list-drill-bookmarks.md) | read | Retrieves all drill bookmarks from Countly. |

### Duration Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Duration Analytics](actions/get-duration-analytics.md) | read | Retrieves all duration analytics from Countly. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves all events from Countly. |

### Event Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Analytics](actions/get-event-analytics.md) | read | Retrieves all event analytics from Countly. |

### Frequency Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Frequency Analytics](actions/get-frequency-analytics.md) | read | Retrieves all frequency analytics from Countly. |

### Funnel

| Action | Operation | Description |
| --- | --- | --- |
| [List Funnels](actions/list-funnels.md) | read | Retrieves all funnels from Countly. |

### Funnel Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Funnel Analytics](actions/get-funnel-analytics.md) | read | Retrieves all funnel analytics from Countly. |

### Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [List Geolocations](actions/list-geolocations.md) | read | Retrieves all geolocations from Countly. |

### Large Segmentation Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Large Segmentation Metadata](actions/get-large-segmentation-metadata.md) | read | Retrieves large segmentation metadata from Countly. |

### Live Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Analytics](actions/get-live-analytics.md) | read | Retrieves all live analytics from Countly. |

### Live Graph

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Graph](actions/get-live-graph.md) | read | Retrieves the live graph from Countly. |

### Location Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Locations Analytics](actions/get-locations-analytics.md) | read | Retrieves all location analytics from Countly. |

### Loyalty Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Loyalty Analytics](actions/get-loyalty-analytics.md) | read | Retrieves all loyalty analytics from Countly. |

### Period Object

| Action | Operation | Description |
| --- | --- | --- |
| [Get Period Object](actions/get-period-object.md) | read | Retrieves the period object from Countly. |

### Push Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Push Messages](actions/list-push-messages.md) | read | Retrieves all push messages from Countly. |

### Segmentation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segmentation](actions/get-segmentation.md) | read | Retrieves all segmentation data from Countly. |

### Segmentation Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segmentation Metadata](actions/get-segmentation-metadata.md) | read | Retrieves all segmentation metadata from Countly. |

### Server Status

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Server](actions/ping-server.md) | read | Retrieves the server status from Countly. |

### Session Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Sessions](actions/get-analytics-sessions.md) | read | Retrieves all analytics sessions from Countly. |
| [Get Sessions Analytics](actions/get-sessions-analytics.md) | read | Retrieves all session analytics from Countly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Countly. |
| [List Users](actions/list-users.md) | read | Retrieves all users from Countly. |

### User Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users Analytics](actions/get-users-analytics.md) | read | Retrieves all user analytics from Countly. |

### User Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves all user details from Countly. |

### User Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Total Users Metric](actions/get-total-users-metric.md) | read | Retrieves the total users metric from Countly. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List User Profiles](actions/list-user-profiles.md) | read | Retrieves all user profiles from Countly. |

