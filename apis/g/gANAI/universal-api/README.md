# <img src="https://images.mindcloud.co/apps/icons/65c2acb952299dfc9a402183-gan_1781896140381.png" alt="GAN.AI logo" width="28" height="28"> GAN.AI: Universal API

Create AI avatars, speech, and personalized videos with GAN.AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gANAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gan.ai
- **Vendor API docs:** https://developer.gan.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Voices](actions/list-voices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avatar](actions/create-avatar.md) | create | Creates an avatar in GAN.AI. |
| [Delete Avatars](actions/delete-avatars.md) | delete | Deletes avatars in bulk from GAN.AI. |
| [Get Avatar Details](actions/get-avatar-details.md) | read | Retrieves details for an avatar in GAN.AI. |
| [List Avatars](actions/list-avatars.md) | read | Retrieves avatars from your GAN.AI account. |

### Avatarinference

| Action | Operation | Description |
| --- | --- | --- |
| [Create Avatar Video](actions/create-avatar-video.md) | create | Creates an avatar video in GAN.AI. |
| [Delete Avatar Videos Bulk](actions/delete-avatar-videos-bulk.md) | delete | Deletes avatar videos in bulk from GAN.AI. |
| [Get Avatar Video Details](actions/get-avatar-video-details.md) | read | Retrieves details for an avatar video in GAN.AI. |
| [List Avatar Videos](actions/list-avatar-videos.md) | read | Retrieves avatar videos from your GAN.AI account. |

### Consent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Consent Passcode](actions/get-consent-passcode.md) | read | Retrieves a passcode for a GAN.AI consent video. |
| [Submit Consent](actions/submit-consent.md) | create | Submits a consent video to GAN.AI. |

### Lipsync

| Action | Operation | Description |
| --- | --- | --- |
| [Create LipSync](actions/create-lip-sync.md) | create | Creates a lip-sync video in GAN.AI. |
| [Delete LipSync Videos Bulk](actions/delete-lip-sync-videos-bulk.md) | delete | Deletes lip-sync videos in bulk from GAN.AI. |
| [Get LipSync Inference Details](actions/get-lip-sync-inference-details.md) | read | Retrieves details for a lip-sync inference in GAN.AI. |
| [List User LipSyncs](actions/list-user-lip-syncs.md) | read | Retrieves lip-sync videos from your GAN.AI account. |

### Photoavatar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Photo Avatar](actions/create-photo-avatar.md) | create | Creates a photo avatar in GAN.AI. |
| [Get Photo Avatar Details](actions/get-photo-avatar-details.md) | read | Retrieves details for a photo avatar in GAN.AI. |
| [List Photo Avatars](actions/list-photo-avatars.md) | read | Retrieves photo avatars from your GAN.AI account. |

### Photoavatarinference

| Action | Operation | Description |
| --- | --- | --- |
| [Create Photo Avatar Inference](actions/create-photo-avatar-inference.md) | create | Creates a talking-head video for a photo avatar in GAN.AI. |
| [Get Photo Avatar Inference Details](actions/get-photo-avatar-inference-details.md) | read | Retrieves details for a photo avatar inference in GAN.AI. |
| [List Photo Avatar Inferences](actions/list-photo-avatar-inferences.md) | read | Retrieves photo avatar inferences from your GAN.AI account. |

### Soundeffectaudio

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sound Effect Audio](actions/get-sound-effect-audio.md) | read | Retrieves Base64 audio for a sound effect in GAN.AI. |

### Soundeffectjob

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Sound Effect](actions/generate-sound-effect.md) | create | Creates generated sound effects in GAN.AI. |
| [List Sound Effect History](actions/list-sound-effect-history.md) | read | Retrieves sound effect generation history from GAN.AI. |

### Texttospeechjob

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Speech](actions/generate-speech.md) | create | Creates text-to-speech audio in GAN.AI. |
| [List Text to Speech History](actions/list-text-to-speech-history.md) | read | Retrieves text-to-speech generation history from GAN.AI. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Add Voice](actions/add-voice.md) | create | Creates a custom voice in GAN.AI. |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes an existing voice from GAN.AI. |
| [List Voices](actions/list-voices.md) | read | Retrieves available voice profiles from GAN.AI. |

