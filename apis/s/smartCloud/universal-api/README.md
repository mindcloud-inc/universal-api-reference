# <img src="https://images.mindcloud.co/apps/icons/2smart-icon-square_1776362896782.png" alt="2Smart Cloud logo" width="28" height="28"> 2Smart Cloud: Universal API

2Smart Cloud is a cloud platform for connecting and supporting Internet of Things devices, including vendor-side product, firmware, layout, dashboard, statistics, and notification management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartCloud/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 236
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://2smart.com/
- **Vendor API docs:** https://cloud.2smart.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get vendor info](actions/get-vendor-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/get-vendor-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (236)

### Aggregated Value

| Action | Operation | Description |
| --- | --- | --- |
| [Aggregated value for topic](actions/get-admin-aggregated-value.md) | read |  |
| [Aggregated value for topic](actions/get-share-v1-aggregated-value.md) | read |  |
| [List timelines](actions/get-timelines-aggregated-value.md) | read |  |

### Api Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create api token](actions/create-vendor-api-tokens.md) | create |  |
| [Delete api token](actions/delete-vendor-api-tokens-by-id-delete.md) | delete |  |
| [Show api token](actions/get-vendor-api-tokens-by-id.md) | read |  |
| [List api tokens](actions/list-vendor-api-tokens.md) | read |  |
| [Update api token](actions/update-vendor-api-tokens-by-id-update.md) | update |  |

### Apple

| Action | Operation | Description |
| --- | --- | --- |
| [Login mobile user with Apple](actions/create-sessions-apple.md) | create |  |
| [Login vendor with Apple](actions/create-vendor-login-apple.md) | create |  |

### Binaries

| Action | Operation | Description |
| --- | --- | --- |
| [Binary upload](actions/create-vendor-binaries.md) | create |  |

### Binaries Mock

| Action | Operation | Description |
| --- | --- | --- |
| [Binary mock upload](actions/create-vendor-binaries-mock.md) | create |  |

### Biometric

| Action | Operation | Description |
| --- | --- | --- |
| [Login mobile user with biometric key](actions/create-sessions-biometric.md) | create |  |
| [Delete biometric key for device](actions/create-users-delete-biometric.md) | create |  |
| [Update mobile user with biometric](actions/create-users-update-biometric.md) | create |  |
| [Check if user has biometric key](actions/list-users-check-biometric.md) | read |  |

### Build Parts

| Action | Operation | Description |
| --- | --- | --- |
| [Create build part](actions/create-vendor-build-parts.md) | create |  |
| [Delete build part](actions/delete-vendor-build-parts-by-id-delete.md) | delete |  |
| [Update build part](actions/factory-vendor-build-parts-by-id-factory.md) | update |  |
| [Update build part](actions/update-vendor-build-parts-by-id.md) | update |  |

### Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Build upload](actions/create-vendor-builds.md) | create |  |

### Bulk

| Action | Operation | Description |
| --- | --- | --- |
| [Create phone number](actions/create-phone-numbers-bulk.md) | create |  |

### Bulk Add

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk add favorite widgets to groups](actions/create-favorite-widget-groups-bulk-add.md) | create |  |

### Bulk Delete

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk delete favorite widgets](actions/create-favorite-widgets-bulk-delete.md) | create |  |
| [Bulk Delete shared device](actions/create-share-link-devices-bulk-delete.md) | create |  |
| [Bulk Delete shared device](actions/create-shared-devices-bulk-delete.md) | create |  |

### Change Password

| Action | Operation | Description |
| --- | --- | --- |
| [Change password mobile user](actions/create-users-change-password.md) | create |  |
| [Update vendor](actions/create-vendor-change-password.md) | create |  |

### Check Biometric

| Action | Operation | Description |
| --- | --- | --- |
| [Check if there is biometric keys for this device](actions/create-devices-by-device-id-check-biometric.md) | create |  |

### Check Exists

| Action | Operation | Description |
| --- | --- | --- |
| [Register mobile user](actions/get-users-check-exists.md) | read |  |

### Check Reset Password Token

| Action | Operation | Description |
| --- | --- | --- |
| [Check reset vendor password token](actions/create-vendor-check-reset-password-token.md) | create |  |

### Clear Abbreviations

| Action | Operation | Description |
| --- | --- | --- |
| [Clear products abbreviations](actions/get-admin-products-clear-abbreviations.md) | read |  |

### Clear Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Clear phone number of mobile user](actions/create-users-clear-phone-number.md) | create |  |

### Contact Us

| Action | Operation | Description |
| --- | --- | --- |
| [Send `contact us` email](actions/create-landing-emails-contact-us.md) | create |  |

### Credentials

| Action | Operation | Description |
| --- | --- | --- |
| [Create favorite widget group](actions/create-devices-by-device-id-credentials.md) | create |  |

### Csrf Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get CSRF Token](actions/list-csrf-token.md) | read |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Archive/Unarchive layout](actions/archive-vendor-dashboards-by-id-archive.md) | delete |  |
| [Create dashboard](actions/create-vendor-dashboards.md) | create |  |
| [Delete dashboard](actions/delete-vendor-dashboards-by-id-delete.md) | delete |  |
| [Show dashboard](actions/get-vendor-dashboards-by-id.md) | read |  |
| [List dashboards](actions/list-vendor-dashboards.md) | read |  |
| [Update dashboard](actions/update-vendor-dashboards-by-id-update.md) | update |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [List devices](actions/list-admin-devices.md) | read |  |

### Facebook

| Action | Operation | Description |
| --- | --- | --- |
| [Login mobile user with Facebook](actions/create-sessions-facebook.md) | create |  |
| [Login vendor with Facebook](actions/create-vendor-login-facebook.md) | create |  |

### Favorite Widget Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk update favorite widgets groups positions](actions/bulk-update-favorite-widget-groups-bulk-update.md) | update |  |
| [Create favorite widget group](actions/create-favorite-widget-groups.md) | create |  |
| [Delete favorite widget group](actions/delete-favorite-widget-groups-by-id-delete.md) | delete |  |
| [Get favorite widgets groups list](actions/list-favorite-widget-groups.md) | read |  |
| [Update favorite widget's group](actions/update-favorite-widget-groups-by-id-update.md) | update |  |

### Favorite Widgets

| Action | Operation | Description |
| --- | --- | --- |
| [Add favorite widget](actions/create-favorite-widgets.md) | create |  |
| [Get favorite widgets list](actions/list-favorite-widgets.md) | read |  |
| [Rename favorite widget's title](actions/rename-favorite-widgets-by-id-rename.md) | update |  |
| [Delete favorite widget](actions/update-favorite-widgets-by-id.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [File upload](actions/create-vendor-files.md) | create |  |
| [File upload](actions/create-vendors-files.md) | create |  |

### Firmware Builds

| Action | Operation | Description |
| --- | --- | --- |
| [Request firmware build link user](actions/create-firmware-builds.md) | create |  |
| [Create firmware build](actions/create-vendor-firmware-builds.md) | create |  |
| [Delete firmware build](actions/delete-vendor-firmware-builds-by-id-delete.md) | delete |  |
| [Show firmware build](actions/get-vendor-firmware-builds-by-id.md) | read |  |
| [List firware builds](actions/list-vendor-firmware-builds.md) | read |  |

### Firmware Changelogs

| Action | Operation | Description |
| --- | --- | --- |
| [Create firmware changelog](actions/create-vendor-firmware-changelogs.md) | create |  |
| [Delete firmware changelog](actions/delete-vendor-firmware-changelogs-by-id-delete.md) | delete |  |
| [List firware changelogs](actions/list-vendor-firmware-changelogs.md) | read |  |
| [Update firmware changelog](actions/update-vendor-firmware-changelogs-by-id-update.md) | update |  |

### Firmwares

| Action | Operation | Description |
| --- | --- | --- |
| [Archive firmware](actions/archive-vendor-firmwares-by-id-archive.md) | delete |  |
| [Create firmware](actions/create-vendor-firmwares.md) | create |  |
| [Delete firmware](actions/delete-vendor-firmwares-by-id-delete.md) | delete |  |
| [Show firmware](actions/get-vendor-firmwares-by-id.md) | read |  |
| [Show firmware](actions/get-vendor-firmwares-by-id-ap.md) | read |  |
| [List firwares](actions/list-vendor-firmwares.md) | read |  |
| [Update firmware](actions/update-vendor-firmwares-by-id-ap-update.md) | update |  |
| [Update firmware](actions/update-vendor-firmwares-by-id-update.md) | update |  |

### Google

| Action | Operation | Description |
| --- | --- | --- |
| [Login mobile user with Google](actions/create-sessions-google.md) | create |  |
| [Login vendor with Google](actions/create-vendor-login-google.md) | create |  |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create invite share](actions/create-shares-invite.md) | create |  |

### Layouts

| Action | Operation | Description |
| --- | --- | --- |
| [Archive/Unarchive dashboard](actions/archive-vendor-layouts-by-id-archive.md) | delete |  |
| [Create layout](actions/create-vendor-layouts.md) | create |  |
| [Delete layout](actions/delete-vendor-layouts-by-id-delete.md) | delete |  |
| [Show layout](actions/get-vendor-layouts-by-id.md) | read |  |
| [List layouts](actions/list-layouts.md) | read |  |
| [List layouts](actions/list-vendor-layouts.md) | read |  |
| [Update layout](actions/update-layouts-by-id-update.md) | update |  |
| [Update layout](actions/update-vendor-layouts-by-id-update.md) | update |  |

### Link Mobile

| Action | Operation | Description |
| --- | --- | --- |
| [Link vendor account to mobile](actions/create-vendor-link-mobile.md) | create |  |

### Locales

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update locales](actions/bulk-update-vendor-locales-bulk-update.md) | update |  |
| [List locales](actions/list-vendor-locales.md) | read |  |

### Login

| Action | Operation | Description |
| --- | --- | --- |
| [Login vendor](actions/create-vendor-login.md) | create |  |

### Logout

| Action | Operation | Description |
| --- | --- | --- |
| [Lougout vendor](actions/create-vendor-logout.md) | create |  |

### Market

| Action | Operation | Description |
| --- | --- | --- |
| [Get market products list](actions/list-market.md) | read |  |

### Market Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get products list for devices](actions/list-market-devices.md) | read |  |

### Market Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create market event](actions/create-market-events.md) | create |  |
| [Create market event](actions/create-vendor-market-events.md) | create |  |

### Mqtt

| Action | Operation | Description |
| --- | --- | --- |
| [Get mqtt credentials for user](actions/get-users-mqtt.md) | read |  |

### Mqtt Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get mqtt credentials for user](actions/create-mqtt-tokens.md) | create |  |

### Notification Configs

| Action | Operation | Description |
| --- | --- | --- |
| [Update notification config](actions/update-notification-configs-by-id-update.md) | update |  |

### Notification Records

| Action | Operation | Description |
| --- | --- | --- |
| [Delete notification record](actions/delete-notification-records-by-id-delete.md) | delete |  |
| [Delete notification record](actions/delete-vendor-notification-records-by-id-delete.md) | delete |  |
| [Show notification record](actions/get-notification-records-by-id.md) | read |  |
| [Show notification record](actions/get-vendor-notification-records-by-id.md) | read |  |
| [List notification record](actions/list-notification-records.md) | read |  |
| [List notification record](actions/list-vendor-notification-records.md) | read |  |
| [Mark notification records as read](actions/mark-read-notification-records-mark-read.md) | update |  |
| [Mark notification records as read](actions/mark-read-vendor-notification-records-mark-read.md) | update |  |
| [Update notification record](actions/update-notification-records-by-id-update.md) | update |  |

### Pairing Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create pairing config](actions/create-vendor-pairing-config.md) | create |  |
| [Show layout](actions/create-vendor-product-by-id-pairing-config.md) | create |  |
| [Delete pairing config](actions/delete-vendor-pairing-config-by-id-delete.md) | delete |  |
| [Update pairing config](actions/update-vendor-pairing-config-by-id.md) | update |  |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Create phone number](actions/create-phone-numbers.md) | create |  |
| [Delete phone number](actions/delete-phone-numbers-by-id-delete.md) | delete |  |
| [List phone trigger](actions/list-phone-numbers.md) | read |  |
| [Update phone trigger](actions/update-phone-numbers-by-id-update.md) | update |  |

### Phone Triggers

| Action | Operation | Description |
| --- | --- | --- |
| [Check phone trigger](actions/check-phone-triggers-by-id-check.md) | update |  |
| [Create phone trigger](actions/create-phone-triggers.md) | create |  |
| [Delete phone trigger](actions/delete-phone-triggers-by-id-delete.md) | delete |  |
| [List phone trigger](actions/list-phone-triggers.md) | read |  |
| [Update phone trigger](actions/update-phone-triggers-by-id-update.md) | update |  |

### Product Versions

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate product version](actions/duplicate-vendor-product-versions-by-id-duplicate.md) | update |  |
| [List products versions major](actions/get-vendor-product-versions-major.md) | read |  |
| [List of product versions](actions/list-product-versions.md) | read |  |
| [List products](actions/list-vendor-product-versions.md) | read |  |
| [Update changelogs](actions/update-changelog-vendor-product-versions-by-id-update-changelog.md) | create |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Archive product](actions/archive-vendor-products-by-id-archive.md) | delete |  |
| [Create Product](actions/create-products.md) | create |  |
| [Create Product](actions/create-vendor-products.md) | create |  |
| [Delete product](actions/delete-vendor-products-by-id-delete.md) | delete |  |
| [Discard product draft](actions/discard-draft-vendor-products-by-id-discard-draft.md) | update |  |
| [Approve products](actions/get-admin-products-approve.md) | read |  |
| [Delete products](actions/get-admin-products-delete.md) | read |  |
| [Hide products](actions/get-admin-products-hide.md) | read |  |
| [Unhide products](actions/get-admin-products-unhide.md) | read |  |
| [Show product](actions/get-products-by-id.md) | read |  |
| [Show product firmware version](actions/get-products-by-id-firmware-version.md) | read |  |
| [Show product firmware version](actions/get-public-products-by-id-firmware-version.md) | read |  |
| [List of product abbreviations](actions/get-vendor-products-abbreviations.md) | read |  |
| [Approve products](actions/get-vendor-products-approve.md) | read |  |
| [Show product](actions/get-vendor-products-by-id.md) | read |  |
| [List products](actions/get-vendor-products-lite.md) | read |  |
| [List products](actions/list-admin-products.md) | read |  |
| [List products](actions/list-products.md) | read |  |
| [List products](actions/list-vendor-products.md) | read |  |
| [Publish product](actions/publish-vendor-products-by-id-publish.md) | update |  |
| [Stage product](actions/stage-vendor-products-by-id-stage.md) | update |  |
| [Unstage product](actions/unstage-vendor-products-by-id-unstage.md) | update |  |
| [Update product](actions/update-vendor-products-by-id-update.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get vendor info](actions/create-vendors-profile.md) | create |  |
| [Profile mobile user](actions/get-users-profile.md) | read |  |
| [Get vendor info](actions/get-vendor-profile.md) | read |  |

### References

| Action | Operation | Description |
| --- | --- | --- |
| [Reference be name](actions/get-public-references-by-name.md) | read |  |
| [Reference be name](actions/get-references-by-name.md) | read |  |
| [Reference be name](actions/get-share-v1-references-by-name.md) | read |  |
| [All references](actions/list-public-references.md) | read |  |
| [All references](actions/list-references.md) | read |  |
| [All references](actions/list-share-v1-references.md) | read |  |

### Refuse

| Action | Operation | Description |
| --- | --- | --- |
| [Refuse products](actions/get-admin-products-refuse.md) | read |  |

### Register

| Action | Operation | Description |
| --- | --- | --- |
| [Register vendor](actions/create-vendor-register.md) | create |  |

### Reported Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Report user issue](actions/create-reported-issues.md) | create |  |
| [Report vendor issue](actions/create-vendor-reported-issues.md) | create |  |
| [Set report as solved](actions/solve-admin-reported-issues-solve-by-id.md) | update |  |
| [Set report as unsolved](actions/unsolve-admin-reported-issues-unsolve-by-id.md) | update |  |

### Request Platform Demo

| Action | Operation | Description |
| --- | --- | --- |
| [Request platform demo](actions/create-vendor-request-platform-demo.md) | create |  |

### Request Reset Password

| Action | Operation | Description |
| --- | --- | --- |
| [Request vendor reset password](actions/create-users-request-reset-password.md) | create |  |
| [Request vendor reset password](actions/create-vendor-request-reset-password.md) | create |  |

### Reset Password

| Action | Operation | Description |
| --- | --- | --- |
| [Reset mobile password](actions/create-users-reset-password.md) | create |  |
| [Reset vendor password](actions/create-vendor-reset-password.md) | create |  |

### Schema Versions

| Action | Operation | Description |
| --- | --- | --- |
| [All products (in production status) schemas](actions/create-share-v1-schema-versions.md) | create |  |

### Schemas

| Action | Operation | Description |
| --- | --- | --- |
| [All products (in production status) schemas](actions/list-public-schemas.md) | read |  |
| [All products (in production status) schemas](actions/list-schemas.md) | read |  |

### Schemas Versions

| Action | Operation | Description |
| --- | --- | --- |
| [All products (in production status) schemas with each major latest versions](actions/create-public-schemas-versions.md) | create |  |
| [All products (in production status) schemas](actions/create-schemas-versions.md) | create |  |
| [All products (in production status) schemas with each major latest versions](actions/list-public-schemas-versions.md) | read |  |
| [All products (in production status) schemas](actions/list-schemas-versions.md) | read |  |

### Selected Widgets

| Action | Operation | Description |
| --- | --- | --- |
| [Add selected widget](actions/create-selected-widgets.md) | create |  |
| [Show selected widget](actions/get-selected-widgets-by-id.md) | read |  |
| [Get selected widgets list](actions/list-selected-widgets.md) | read |  |

### Sensors Info

| Action | Operation | Description |
| --- | --- | --- |
| [Sensor info create](actions/create-vendor-sensors-info.md) | create |  |
| [Delete sensor info](actions/delete-vendor-sensors-info-delete.md) | delete |  |
| [List sensors info](actions/list-vendor-sensors-info.md) | read |  |
| [Sensor info update](actions/update-vendor-sensors-info-update.md) | update |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Login mobile user](actions/create-sessions.md) | create |  |

### Share Link Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete shared device](actions/delete-share-link-devices-by-id-delete.md) | delete |  |
| [List shared devices](actions/list-share-link-devices.md) | read |  |
| [Update shared device](actions/update-share-link-devices-by-id-update.md) | update |  |

### Share Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create share link](actions/create-share-links.md) | create |  |
| [Delete share link](actions/delete-share-links-by-id-delete.md) | delete |  |
| [Show share link](actions/get-share-links-by-id.md) | read |  |
| [Show share-link](actions/get-share-v1-link.md) | read |  |
| [Show share-link](actions/get-share-v1-short-link-by-id.md) | read |  |
| [List share links](actions/list-share-links.md) | read |  |
| [Update share link](actions/update-share-links-by-id-update.md) | update |  |

### Shared Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete shared device](actions/delete-shared-devices-by-id-delete.md) | delete |  |
| [List shared devices](actions/list-shared-devices.md) | read |  |
| [Update shared device](actions/update-shared-devices-by-id-update.md) | update |  |

### Shares

| Action | Operation | Description |
| --- | --- | --- |
| [Create share](actions/create-shares.md) | create |  |
| [Delete share](actions/delete-shares-by-id-delete.md) | delete |  |
| [List shares](actions/list-shares.md) | read |  |
| [Unhide share](actions/unhide-shares-by-id-unhide.md) | update |  |
| [Update share](actions/update-shares-by-id-update.md) | update |  |

### Slack Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Add slack webhook](actions/create-slack-webhooks.md) | create |  |
| [Delete slack webhook](actions/delete-slack-webhooks-by-id-delete.md) | delete |  |
| [Get slack webhooks list](actions/list-slack-webhooks.md) | read |  |
| [Update slack webhook](actions/update-slack-webhooks-by-id-update.md) | update |  |

### Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Bar statistics](actions/get-vendor-statistics-bar.md) | read |  |
| [List statistics intervals](actions/get-vendor-statistics-intervals.md) | read |  |
| [Pie statistics](actions/get-vendor-statistics-pie.md) | read |  |
| [Pie statistics](actions/get-vendor-statistics-version-progress.md) | read |  |
| [List statistics versions](actions/get-vendor-statistics-versions.md) | read |  |
| [List statistics](actions/list-vendor-statistics.md) | read |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [User survey](actions/create-vendor-survey.md) | create |  |

### Telegram Chat Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Add telegram chat_id](actions/create-telegram-chat-ids.md) | create |  |
| [Delete telegram chat id](actions/delete-telegram-chat-ids-by-id-delete.md) | delete |  |
| [Get telegram chat ids list](actions/list-telegram-chat-ids.md) | read |  |
| [Update telegram chats's info](actions/update-telegram-chat-ids-by-id-update.md) | update |  |

### Timelines

| Action | Operation | Description |
| --- | --- | --- |
| [List share timelines number](actions/get-share-v1-timelines-number.md) | read |  |
| [List share timelines string](actions/get-share-v1-timelines-string.md) | read |  |
| [List timelines number](actions/get-timelines-number.md) | read |  |
| [List timelines string](actions/get-timelines-string.md) | read |  |
| [List timelines number](actions/get-vendor-timelines-number.md) | read |  |
| [List timelines string](actions/get-vendor-timelines-string.md) | read |  |
| [List timelines](actions/list-share-v1-timelines.md) | read |  |
| [List timelines](actions/list-timelines.md) | read |  |
| [List timelines](actions/list-vendor-timelines.md) | read |  |

### Topics

| Action | Operation | Description |
| --- | --- | --- |
| [List share](actions/list-shares-topics.md) | read |  |

### Translate

| Action | Operation | Description |
| --- | --- | --- |
| [Translate widget values](actions/translate-vendor-translate.md) | update |  |

### Update

| Action | Operation | Description |
| --- | --- | --- |
| [Update vendor](actions/update-vendor-update.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Register mobile user](actions/create-users.md) | create |  |
| [Delete mobile user](actions/delete-mobile-user.md) | create |  |
| [Update mobile user](actions/update-users-update.md) | update |  |

### Validate Reset Password Code

| Action | Operation | Description |
| --- | --- | --- |
| [Validate reset password code](actions/create-users-validate-reset-password-code.md) | create |  |

### Verify

| Action | Operation | Description |
| --- | --- | --- |
| [Verify share emails](actions/create-shares-verify.md) | create |  |

### Version Intervals

| Action | Operation | Description |
| --- | --- | --- |
| [List statistics intervals](actions/list-vendor-statistics-version-intervals.md) | read |  |

### Whatsapp Chat Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Add WhatsApp chat_id](actions/create-whatsapp-chat-ids.md) | create |  |
| [Delete WhatsApp chat id](actions/delete-whatsapp-chat-ids-by-id-delete.md) | delete |  |
| [Get WhatsApp chat ids list](actions/list-whatsapp-chat-ids.md) | read |  |
| [Update WhatsApp chats's info](actions/update-whatsapp-chat-ids-by-id-update.md) | update |  |

