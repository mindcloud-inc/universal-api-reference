# <img src="https://images.mindcloud.co/apps/icons/cuttly_1774455724797.png" alt="Cutt.ly logo" width="28" height="28"> Cutt.ly: Universal API

Cutt.ly shortens links, manages aliases and branded domains, and returns analytics for shortened URLs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cuttly/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cutt.ly/
- **Vendor API docs:** https://cutt.ly/cuttly-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Link Statistics](actions/get-link-statistics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cuttly/actions/get-link-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stats": "string"
  }
}'
```

## Actions (24)

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Add Link Tag](actions/add-link-tag.md) | update | Adds a tag to a shortened link in Cutt.ly. |
| [Change Link Alias](actions/change-link-alias.md) | update | Updates the alias of a shortened link in Cutt.ly. |
| [Change Source URL](actions/change-source-url.md) | update | Updates the destination URL of a shortened link in Cutt.ly. |
| [Delete Link](actions/delete-link.md) | delete | Deletes a shortened link from Cutt.ly. |
| [Remove AB/C Test](actions/remove-abc-test.md) | update | Removes an AB/C test from a shortened link in Cutt.ly. |
| [Remove Expiration](actions/remove-expiration.md) | update | Removes expiration from a shortened link in Cutt.ly. |
| [Remove Mobile Redirect](actions/remove-mobile-redirect.md) | update | Removes a mobile redirect from a shortened link in Cutt.ly. |
| [Remove Unique Clicks](actions/remove-unique-clicks.md) | update | Disables unique-click counting for a shortened link in Cutt.ly. |
| [Set AB Test](actions/set-ab-test.md) | update | Sets an AB test for a shortened link in Cutt.ly. |
| [Set ABC Test](actions/set-abc-test.md) | update | Sets an ABC test for a shortened link in Cutt.ly. |
| [Set Android Deferred Deep Link](actions/set-android-deferred-deep-link.md) | update | Sets an Android deferred deep link for a shortened link in Cutt.ly. |
| [Set Click Expiration](actions/set-click-expiration.md) | update | Sets click-based expiration for a shortened link in Cutt.ly. |
| [Set Date Expiration](actions/set-date-expiration.md) | update | Sets date-based expiration for a shortened link in Cutt.ly. |
| [Set Link Password](actions/set-link-password.md) | update | Sets or removes a password for a shortened link in Cutt.ly. |
| [Set Link Title](actions/set-link-title.md) | update | Updates the title of a shortened link in Cutt.ly. |
| [Set Mobile Redirect](actions/set-mobile-redirect.md) | update | Sets a mobile redirect for a shortened link in Cutt.ly. |
| [Set Unique Clicks](actions/set-unique-clicks.md) | update | Sets the unique-click window for a shortened link in Cutt.ly. |
| [Set Unique Clicks to 15 Minutes](actions/set-unique-clicks-to15-minutes.md) | update | Enables 15-minute unique clicks for a shortened link in Cutt.ly. |
| [Shorten Link](actions/shorten-link.md) | create | Creates a shortened link in Cutt.ly. |
| [Shorten Link With Alias](actions/shorten-link-with-alias.md) | create | Creates a shortened link with a custom alias in Cutt.ly. |
| [Shorten Link With Custom Domain](actions/shorten-link-with-custom-domain.md) | create | Creates a shortened link with a custom domain in Cutt.ly. |
| [Shorten Link With Public Stats](actions/shorten-link-with-public-stats.md) | create | Creates a shortened link with public click stats in Cutt.ly. |

### Link Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Statistics](actions/get-link-statistics.md) | read | Retrieves click statistics for a shortened link in Cutt.ly. |
| [Get Link Statistics By Date Range](actions/get-link-statistics-by-date-range.md) | read | Retrieves date-range click statistics for a shortened link in Cutt.ly. |

