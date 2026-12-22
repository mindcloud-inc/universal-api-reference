# <img src="https://images.mindcloud.co/apps/icons/vdo-cipher_1775957558932.png" alt="VdoCipher logo" width="28" height="28"> VdoCipher: Universal API

Secure video hosting and streaming APIs for uploading, managing, protecting, and playing back VdoCipher videos.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vdoCipher/latest
- **Category:** Content & Files / Storage
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vdocipher.com/
- **Vendor API docs:** https://www.vdocipher.com/page/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Videos](actions/list-videos.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Chapter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Chapters](actions/get-video-chapters.md) | read | Retrieves video chapters from VdoCipher. |
| [Update Video Chapters](actions/update-video-chapters.md) | update | Updates video chapters in VdoCipher. |

### Playback Otp

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video OTP](actions/create-video-otp.md) | create | Creates a playback OTP in VdoCipher. |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Policy](actions/create-policy.md) | create | Creates a new policy in VdoCipher. |
| [Delete Policy](actions/delete-policy.md) | delete | Deletes an existing policy from VdoCipher. |
| [List Policies](actions/list-policies.md) | read | Lists policies in VdoCipher. |
| [Update Policy](actions/update-policy.md) | update | Updates an existing policy in VdoCipher. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video](actions/delete-video.md) | delete | Deletes an existing video from VdoCipher. |
| [Get Video](actions/get-video.md) | read | Retrieves video details from VdoCipher. |
| [Import Video URL](actions/import-video-url.md) | create | Imports a video from a URL into VdoCipher. |
| [List Videos](actions/list-videos.md) | read | Lists videos in VdoCipher. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in VdoCipher. |

### Video File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video File](actions/delete-video-file.md) | delete | Deletes an existing video file from VdoCipher. |
| [Get Video File Download Url](actions/get-video-file-download-url.md) | read | Retrieves a video file download URL from VdoCipher. |
| [List Video Files](actions/list-video-files.md) | read | Lists video files in VdoCipher. |
| [Upload Video File](actions/upload-video-file.md) | create | Uploads a poster or subtitle file to VdoCipher. |

### Video Parameter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Parameters](actions/get-video-parameters.md) | read | Retrieves video parameters from VdoCipher. |
| [Update Video Parameters](actions/update-video-parameters.md) | update | Updates video parameters in VdoCipher. |

### Video Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Video Tags](actions/add-video-tags.md) | update | Adds tags to videos in VdoCipher. |
| [List Video Tags](actions/list-video-tags.md) | read | Lists video tags in VdoCipher. |
| [Set Video Tags](actions/set-video-tags.md) | update | Replaces video tags for a VdoCipher video. |

### Video Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video Upload Policy](actions/create-video-upload-policy.md) | read | Retrieves an upload policy for a new VdoCipher video. |
| [Replace Video Upload Policy](actions/replace-video-upload-policy.md) | read | Retrieves an upload policy for replacing a VdoCipher video. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in VdoCipher. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from VdoCipher. |
| [List Webhooks](actions/list-webhooks.md) | read | Lists webhooks in VdoCipher. |

