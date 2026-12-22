# <img src="https://images.mindcloud.co/apps/icons/nifty-images_1774637169241.png" alt="NiftyImages logo" width="28" height="28"> NiftyImages: Universal API

Create personalized images, countdown timers, maps, and real-time email marketing visuals with the NiftyImages API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/niftyImages/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://niftyimages.com
- **Vendor API docs:** https://api.niftyimages.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Widgets](actions/list-widgets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-widgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bee Plugin User

| Action | Operation | Description |
| --- | --- | --- |
| [List Bee Plugin Users](actions/list-bee-plugin-users.md) | read | Retrieves Bee Plugin users from NiftyImages. |
| [Set Bee Plugin User Suspended](actions/set-bee-plugin-user-suspended.md) | update | Updates a Bee Plugin user suspension in NiftyImages. |

### Bee Plugin User Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Bee Plugin User Images](actions/list-bee-plugin-user-images.md) | read | Retrieves Bee Plugin user images from NiftyImages. |

### Chatfuel Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create ChatFuel Response Image](actions/create-chat-fuel-response-image.md) | create | Creates a ChatFuel response image in NiftyImages. |

### Data Store Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store Fields](actions/list-store-fields.md) | read | Retrieves data store fields from NiftyImages. |

### Data Store Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Store Record By ID](actions/delete-store-record-by-id.md) | delete | Deletes a data store record from NiftyImages by record ID. |
| [Delete Store Record By Payload](actions/delete-store-record-by-payload.md) | delete | Deletes a data store record from NiftyImages by payload. |
| [Upsert Store Record](actions/upsert-store-record.md) | update | Updates or creates a data store record in NiftyImages. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Image](actions/delete-image.md) | delete | Deletes an image from NiftyImages. |
| [Get Image Details](actions/get-image-details.md) | read | Retrieves image details from NiftyImages. |
| [List Images](actions/list-images.md) | read | Retrieves images from NiftyImages. |

### Image Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregated Image Stats](actions/get-image-stats.md) | read | Retrieves aggregated image stats from NiftyImages. |

### Manychat Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create ManyChat Response Image](actions/create-many-chat-response-image.md) | create | Creates a ManyChat response image in NiftyImages. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map Details](actions/get-map-details.md) | read | Retrieves map details from NiftyImages. |
| [List Maps](actions/list-maps.md) | read | Retrieves maps from NiftyImages. |

### Map Location

| Action | Operation | Description |
| --- | --- | --- |
| [Add Map Location](actions/add-map-location.md) | create | Creates a new map location in NiftyImages. |
| [Delete Map Location By Location ID](actions/delete-map-location-by-location-id.md) | delete | Deletes a map location from NiftyImages by location ID. |
| [Delete Map Location By Nifty ID](actions/delete-map-location-by-nifty-id.md) | delete | Deletes a map location from NiftyImages by Nifty ID. |
| [Search Map Locations By Address](actions/search-map-locations-by-address.md) | read | Finds map locations in NiftyImages by address. |
| [Search Map Locations By Coordinates](actions/search-map-locations-by-coordinates.md) | read | Finds map locations in NiftyImages by coordinates. |
| [Search Map Locations By Location ID](actions/search-map-locations-by-location-id.md) | read | Finds map locations in NiftyImages by location ID. |
| [Search Map Locations By Nifty ID](actions/search-map-locations-by-nifty-id.md) | read | Finds map locations in NiftyImages by Nifty ID. |
| [Update Map Location](actions/update-map-location.md) | update | Updates an existing map location in NiftyImages. |

### Personalized Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Personalized Image Details](actions/get-personalized-image-details.md) | read | Retrieves personalized image details from NiftyImages. |
| [Update Personalized Image Font Color](actions/update-personalized-image-font-color.md) | update | Updates personalized image font color in NiftyImages. |
| [Update Personalized Image Text](actions/update-personalized-image-text.md) | update | Updates personalized image text in NiftyImages. |

### Photoshop Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Photoshop Image Details](actions/get-photoshop-image-details.md) | read | Retrieves Photoshop image details from NiftyImages. |
| [Update Photoshop Image Layers](actions/update-photoshop-image-layers.md) | update | Updates Photoshop image layers in NiftyImages. |
| [Update Photoshop Layer Visibility](actions/update-photoshop-layer-visibility.md) | update | Updates Photoshop layer visibility in NiftyImages. |
| [Update Photoshop Shape Color](actions/update-photoshop-shape-color.md) | update | Updates a Photoshop shape color in NiftyImages. |
| [Update Photoshop Smart Object Image](actions/update-photoshop-smart-object-image.md) | update | Updates a Photoshop smart object image in NiftyImages. |
| [Update Photoshop Text Layer](actions/update-photoshop-text-layer.md) | update | Updates a Photoshop text layer in NiftyImages. |

### Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Update Timer Target Date](actions/update-timer-target-date.md) | update | Updates a timer target date in NiftyImages. |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [List Widgets](actions/list-widgets.md) | read | Retrieves widgets from NiftyImages. |

### Widget Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Widget Images](actions/list-widget-images.md) | read | Retrieves widget images from NiftyImages. |

### Widget Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget Stats Summary](actions/get-widget-stats-summary.md) | read | Retrieves widget stats summary from NiftyImages. |

### Widget User

| Action | Operation | Description |
| --- | --- | --- |
| [List Widget Users](actions/list-widget-users.md) | read | Retrieves widget users from NiftyImages. |
| [Set Widget User Suspended](actions/set-widget-user-suspended.md) | update | Updates a widget user suspension in NiftyImages. |

### Widget User Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Widget User Images](actions/list-widget-user-images.md) | read | Retrieves widget user images from NiftyImages. |

### Widget User Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget User Stats](actions/get-widget-user-stats.md) | read | Retrieves widget user stats from NiftyImages. |

