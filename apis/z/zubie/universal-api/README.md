# <img src="https://images.mindcloud.co/apps/icons/zubie_1776366132228.png" alt="Zubie logo" width="28" height="28"> Zubie: Universal API

Access Zubie Zinc fleet telematics data including accounts, devices, events, groups, places, schedules, tags, trips, users, vehicles, media, and visits.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zubie/latest
- **Category:** Support / Field Service
- **Actions:** 49
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zubie.com
- **Vendor API docs:** https://developer.zubie.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Profile](actions/get-current-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (49)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trip](actions/get-trip.md) | read | Retrieves a trip from Zubie. |
| [List Trips](actions/list-trips.md) | read | Retrieves trips from Zubie. |
| [List Vehicle Battery History](actions/list-vehicle-battery-history.md) | read | Retrieves vehicle battery history from Zubie. |
| [List Visits](actions/list-visits.md) | read | Retrieves visits from Zubie. |
| [Update Trip](actions/update-trip.md) | update | Updates an existing trip in Zubie. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/create-vehicle.md) | create | Creates a vehicle in Zubie. |
| [Delete Vehicle](actions/delete-vehicle.md) | delete | Deletes a vehicle from Zubie. |
| [Get Vehicle](actions/get-vehicle.md) | read | Retrieves a vehicle from Zubie. |
| [List Nearby Vehicles](actions/list-nearby-vehicles.md) | read | Retrieves nearby vehicles from Zubie. |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from Zubie. |
| [Update Vehicle](actions/update-vehicle.md) | update | Updates an existing vehicle in Zubie. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device](actions/get-device.md) | read | Retrieves a device from Zubie. |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from Zubie. |
| [Update Device](actions/update-device.md) | update | Updates an existing device in Zubie. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Zubie. |
| [List Events By Type](actions/list-events-by-type.md) | read | Retrieves events by type from Zubie. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Media File](actions/fetch-media-file.md) | read | Retrieves a media file from Zubie. |
| [Get Media Metadata](actions/get-media-metadata.md) | read | Retrieves media metadata from Zubie. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a group in Zubie. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Zubie. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Zubie. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Zubie. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Deactivate Group](actions/deactivate-group.md) | delete | Deactivates a group in Zubie. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in Zubie. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Zubie. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Zubie. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Zubie. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Place](actions/create-place.md) | create | Creates a place in Zubie. |
| [Delete Place](actions/delete-place.md) | delete | Deletes a place from Zubie. |
| [Get Place](actions/get-place.md) | read | Retrieves a place from Zubie. |
| [Get Trip Points](actions/get-trip-points.md) | read | Retrieves trip points from Zubie. |
| [List Places](actions/list-places.md) | read | Retrieves places from Zubie. |
| [Update Place](actions/update-place.md) | update | Updates an existing place in Zubie. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Group Memberships](actions/apply-group-memberships.md) | update | Applies group memberships in Zubie. |
| [Apply Tag](actions/apply-tag.md) | update | Applies a tag in Zubie. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Settings](actions/get-account-settings.md) | read | Retrieves account settings from Zubie. |
| [Update Account Settings](actions/update-account-settings.md) | update | Updates account settings in Zubie. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a schedule in Zubie. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes a schedule from Zubie. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves a schedule from Zubie. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Zubie. |
| [Update Schedule](actions/update-schedule.md) | update | Updates an existing schedule in Zubie. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Zubie. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the current user profile from Zubie. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in Zubie. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Zubie. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Zubie. |
| [List Users](actions/list-users.md) | read | Retrieves users from Zubie. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Zubie. |

