# <img src="https://images.mindcloud.co/apps/icons/mux-icon-square-1024_1775762830582.png" alt="Mux logo" width="28" height="28"> Mux: Universal API

Mux provides APIs for video assets, live streams, direct uploads, playback restrictions, URL signing keys, delivery usage, DRM configurations, and transcription vocabularies.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mux/latest
- **Actions:** 59
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mux.com/
- **Vendor API docs:** https://www.mux.com/docs/core/mux-fundamentals

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assets](actions/list-assets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mux/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (59)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create an Asset](actions/create-an-asset.md) | create |  |
| [Create Asset Playback ID](actions/create-asset-playback-id.md) | create |  |
| [Create Asset Static Rendition](actions/create-asset-static-rendition.md) | create |  |
| [Create Asset Track](actions/create-asset-track.md) | create |  |
| [Delete an Asset](actions/delete-an-asset.md) | delete |  |
| [Delete Asset Playback ID](actions/delete-asset-playback-id.md) | delete |  |
| [Delete Asset Static Rendition](actions/delete-asset-static-rendition.md) | delete |  |
| [Delete Asset Track](actions/delete-asset-track.md) | delete |  |
| [Generate Asset Track Subtitles](actions/generate-asset-track-subtitles.md) | create |  |
| [Retrieve an Asset](actions/retrieve-an-asset.md) | read |  |
| [Retrieve Asset Input Info](actions/retrieve-asset-input-info.md) | read |  |
| [Retrieve Asset Playback ID](actions/retrieve-asset-playback-id.md) | read |  |
| [Update an Asset](actions/update-an-asset.md) | update |  |
| [Update Asset Master Access](actions/update-asset-master-access.md) | update |  |
| [Update Asset MP4 Support](actions/update-asset-mp4-support.md) | update |  |
| [Update Asset Track](actions/update-asset-track.md) | update |  |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription Vocabulary](actions/create-transcription-vocabulary.md) | create |  |
| [Delete Transcription Vocabulary](actions/delete-transcription-vocabulary.md) | delete |  |
| [List Transcription Vocabularies](actions/list-transcription-vocabularies.md) | read |  |
| [Retrieve Transcription Vocabulary](actions/retrieve-transcription-vocabulary.md) | read |  |
| [Update Transcription Vocabulary](actions/update-transcription-vocabulary.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Direct Upload](actions/cancel-direct-upload.md) | update |  |
| [Create Direct Upload](actions/create-direct-upload.md) | create |  |
| [List Direct Uploads](actions/list-direct-uploads.md) | read |  |
| [Retrieve Direct Upload](actions/retrieve-direct-upload.md) | read |  |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playback Restriction](actions/create-playback-restriction.md) | create |  |
| [Delete Playback Restriction](actions/delete-playback-restriction.md) | delete |  |
| [List DRM Configurations](actions/list-drm-configurations.md) | read |  |
| [List Playback Restrictions](actions/list-playback-restrictions.md) | read |  |
| [Retrieve DRM Configuration](actions/retrieve-drm-configuration.md) | read |  |
| [Retrieve Playback Restriction](actions/retrieve-playback-restriction.md) | read |  |
| [Update Referrer Playback Restriction](actions/update-referrer-playback-restriction.md) | update |  |
| [Update User Agent Restriction](actions/update-user-agent-restriction.md) | update |  |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Live Stream](actions/create-a-live-stream.md) | create |  |
| [Create Live Stream Playback ID](actions/create-live-stream-playback-id.md) | create |  |
| [Create Live Stream Simulcast Target](actions/create-live-stream-simulcast-target.md) | create |  |
| [Delete a Live Stream](actions/delete-a-live-stream.md) | delete |  |
| [Delete Live Stream New Asset Static Renditions](actions/delete-live-stream-new-asset-static-renditions.md) | delete |  |
| [Delete Live Stream Playback ID](actions/delete-live-stream-playback-id.md) | delete |  |
| [Delete Live Stream Simulcast Target](actions/delete-live-stream-simulcast-target.md) | delete |  |
| [Disable a Live Stream](actions/disable-a-live-stream.md) | update |  |
| [Enable a Live Stream](actions/enable-a-live-stream.md) | update |  |
| [List Live Streams](actions/list-live-streams.md) | read |  |
| [Reset Live Stream Key](actions/reset-live-stream-key.md) | update |  |
| [Retrieve a Live Stream](actions/retrieve-a-live-stream.md) | read |  |
| [Retrieve Live Stream Playback ID](actions/retrieve-live-stream-playback-id.md) | read |  |
| [Retrieve Live Stream Simulcast Target](actions/retrieve-live-stream-simulcast-target.md) | read |  |
| [Retrieve Playback ID Owner](actions/retrieve-playback-id-owner.md) | read |  |
| [Signal Live Stream Complete](actions/signal-live-stream-complete.md) | update |  |
| [Update a Live Stream](actions/update-a-live-stream.md) | update |  |
| [Update Live Stream Embedded Subtitles](actions/update-live-stream-embedded-subtitles.md) | update |  |
| [Update Live Stream Generated Subtitles](actions/update-live-stream-generated-subtitles.md) | update |  |
| [Update Live Stream New Asset Static Renditions](actions/update-live-stream-new-asset-static-renditions.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Delivery Usage](actions/list-delivery-usage.md) | read |  |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Create URL Signing Key](actions/create-url-signing-key.md) | create |  |
| [Delete URL Signing Key](actions/delete-url-signing-key.md) | delete |  |
| [List URL Signing Keys](actions/list-url-signing-keys.md) | read |  |
| [Retrieve URL Signing Key](actions/retrieve-url-signing-key.md) | read |  |

