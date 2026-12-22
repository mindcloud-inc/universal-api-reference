# <img src="https://images.mindcloud.co/apps/icons/pixabay_1776102927953.png" alt="Pixabay logo" width="28" height="28"> Pixabay: Universal API

Pixabay provides a REST API for searching and retrieving royalty-free images and videos from the Pixabay media library.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pixabay/latest
- **Actions:** 57
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pixabay.com/
- **Vendor API docs:** https://pixabay.com/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Images](actions/search-images.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixabay/actions/search-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (57)

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image by ID](actions/get-image-by-id.md) | read | Finds an image in Pixabay by ID. |
| [Search Animal Images](actions/search-animal-images.md) | read | Finds animal images in Pixabay. |
| [Search Background Images](actions/search-background-images.md) | read | Finds background images in Pixabay. |
| [Search Building Images](actions/search-building-images.md) | read | Finds building images in Pixabay. |
| [Search Business Images](actions/search-business-images.md) | read | Finds business images in Pixabay. |
| [Search Computer Images](actions/search-computer-images.md) | read | Finds computer images in Pixabay. |
| [Search Editor's Choice Images](actions/search-editors-choice-images.md) | read | Finds editor's choice images in Pixabay. |
| [Search Education Images](actions/search-education-images.md) | read | Finds education images in Pixabay. |
| [Search Fashion Images](actions/search-fashion-images.md) | read | Finds fashion images in Pixabay. |
| [Search Feeling Images](actions/search-feeling-images.md) | read | Finds images about feelings in Pixabay. |
| [Search Food Images](actions/search-food-images.md) | read | Finds food images in Pixabay. |
| [Search Health Images](actions/search-health-images.md) | read | Finds health images in Pixabay. |
| [Search Horizontal Images](actions/search-horizontal-images.md) | read | Finds horizontal images in Pixabay. |
| [Search Illustrations](actions/search-illustrations.md) | read | Finds illustrations in Pixabay. |
| [Search Images](actions/search-images.md) | read | Finds images in Pixabay. |
| [Search Industry Images](actions/search-industry-images.md) | read | Finds industry images in Pixabay. |
| [Search Latest Images](actions/search-latest-images.md) | read | Finds the latest images in Pixabay. |
| [Search Music Images](actions/search-music-images.md) | read | Finds music images in Pixabay. |
| [Search Nature Images](actions/search-nature-images.md) | read | Finds nature images in Pixabay. |
| [Search People Images](actions/search-people-images.md) | read | Finds people images in Pixabay. |
| [Search Photos](actions/search-photos.md) | read | Finds photos in Pixabay. |
| [Search Place Images](actions/search-place-images.md) | read | Finds images of places in Pixabay. |
| [Search Religion Images](actions/search-religion-images.md) | read | Finds religion images in Pixabay. |
| [Search Safe Images](actions/search-safe-images.md) | read | Finds safe images in Pixabay. |
| [Search Science Images](actions/search-science-images.md) | read | Finds science images in Pixabay. |
| [Search Sports Images](actions/search-sports-images.md) | read | Finds sports images in Pixabay. |
| [Search Transportation Images](actions/search-transportation-images.md) | read | Finds transportation images in Pixabay. |
| [Search Travel Images](actions/search-travel-images.md) | read | Finds travel images in Pixabay. |
| [Search Vectors](actions/search-vectors.md) | read | Finds vector images in Pixabay. |
| [Search Vertical Images](actions/search-vertical-images.md) | read | Finds vertical images in Pixabay. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video by ID](actions/get-video-by-id.md) | read | Finds a video in Pixabay by ID. |
| [Search Animal Videos](actions/search-animal-videos.md) | read | Finds animal videos in Pixabay. |
| [Search Animations](actions/search-animations.md) | read | Finds animations in Pixabay. |
| [Search Background Videos](actions/search-background-videos.md) | read | Finds background videos in Pixabay. |
| [Search Building Videos](actions/search-building-videos.md) | read | Finds building videos in Pixabay. |
| [Search Business Videos](actions/search-business-videos.md) | read | Finds business videos in Pixabay. |
| [Search Computer Videos](actions/search-computer-videos.md) | read | Finds computer videos in Pixabay. |
| [Search Editor's Choice Videos](actions/search-editors-choice-videos.md) | read | Finds editor's choice videos in Pixabay. |
| [Search Education Videos](actions/search-education-videos.md) | read | Finds education videos in Pixabay. |
| [Search Fashion Videos](actions/search-fashion-videos.md) | read | Finds fashion videos in Pixabay. |
| [Search Feeling Videos](actions/search-feeling-videos.md) | read | Finds videos about feelings in Pixabay. |
| [Search Films](actions/search-films.md) | read | Finds films in Pixabay. |
| [Search Food Videos](actions/search-food-videos.md) | read | Finds food videos in Pixabay. |
| [Search Health Videos](actions/search-health-videos.md) | read | Finds health videos in Pixabay. |
| [Search Industry Videos](actions/search-industry-videos.md) | read | Finds industry videos in Pixabay. |
| [Search Latest Videos](actions/search-latest-videos.md) | read | Finds the latest videos in Pixabay. |
| [Search Music Videos](actions/search-music-videos.md) | read | Finds music videos in Pixabay. |
| [Search Nature Videos](actions/search-nature-videos.md) | read | Finds nature videos in Pixabay. |
| [Search People Videos](actions/search-people-videos.md) | read | Finds people videos in Pixabay. |
| [Search Place Videos](actions/search-place-videos.md) | read | Finds videos of places in Pixabay. |
| [Search Religion Videos](actions/search-religion-videos.md) | read | Finds religion videos in Pixabay. |
| [Search Safe Videos](actions/search-safe-videos.md) | read | Finds safe videos in Pixabay. |
| [Search Science Videos](actions/search-science-videos.md) | read | Finds science videos in Pixabay. |
| [Search Sports Videos](actions/search-sports-videos.md) | read | Finds sports videos in Pixabay. |
| [Search Transportation Videos](actions/search-transportation-videos.md) | read | Finds transportation videos in Pixabay. |
| [Search Travel Videos](actions/search-travel-videos.md) | read | Finds travel videos in Pixabay. |
| [Search Videos](actions/search-videos.md) | read | Finds videos in Pixabay. |

