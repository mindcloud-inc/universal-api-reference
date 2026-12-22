# <img src="https://images.mindcloud.co/apps/icons/facebook_1782742775472.png" alt="Facebook logo" width="28" height="28"> Facebook: Universal API

Connect Facebook Pages, Meta Business assets, and advertising data to workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/facebook/latest
- **Category:** Marketing / Social Media
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.facebook.com/business
- **Vendor API docs:** https://developers.facebook.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pages](actions/list-pages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/facebook/actions/list-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Ad Accounts](actions/list-ad-accounts.md) | read | Retrieve a list of the advertising accounts to which the authenticated user has access. |
| [List Businesses](actions/list-businesses.md) | read | Retrieve a list of the business accounts to which the authenticated user has access. |

### Ad Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Ad Campaign Query](actions/ad-campaign-query.md) | read |  |

### Ads

| Action | Operation | Description |
| --- | --- | --- |
| [Ad Account Ads Query](actions/ad-account-ads-query.md) | read |  |
| [List Daily Ad Insights](actions/list-daily-ad-insights.md) | read | Retrieves daily spend, clicks, and conversion events for Meta ads. |

### Instagram Media

| Action | Operation | Description |
| --- | --- | --- |
| [Publish Instagram Media](actions/publish-instagram-media.md) | create |  |

### Instagram Media Container

| Action | Operation | Description |
| --- | --- | --- |
| [Create Instagram Carousel Container](actions/create-instagram-carousel-container.md) | create |  |
| [Create Instagram Image Container](actions/create-instagram-image-container.md) | create |  |
| [Create Instagram Image Story Container](actions/create-instagram-image-story-container.md) | create |  |
| [Create Instagram Resumable Reel Container](actions/create-instagram-resumable-reel-container.md) | create |  |
| [Get Instagram Container Status](actions/get-instagram-container-status.md) | read |  |
| [Upload Instagram Container Video](actions/upload-instagram-container-video.md) | create |  |

### Instagram Publishing Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Publishing Limit](actions/get-instagram-publishing-limit.md) | read |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read | List pages you manage/own |

### Page Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page Photo](actions/create-page-photo.md) | create |  |

### Page Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page Post](actions/create-page-post.md) | create |  |

### Page Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page Video](actions/create-page-video.md) | create |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Owned Pages](actions/get-owned-pages.md) | read | Retrieve a list of Pages owned by the specified business account. |
| [Get Page Insights](actions/get-page-insights.md) | read | Get analytics and metrics for a Page. |

