# <img src="https://images.mindcloud.co/apps/icons/remastermedia-icon_1776711765300.png" alt="RemasterMedia logo" width="28" height="28"> RemasterMedia: Universal API

RemasterMedia is an audio and video sound-processing API for uploading media, applying remastering and noise-reduction actions, generating derived media assets, and retrieving mediafile details and presets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/remasterMedia/latest
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.remastermedia.com
- **Vendor API docs:** https://www.remastermedia.com/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Mediafile](actions/get-mediafile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remasterMedia/actions/get-mediafile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (14)

### Auth Token

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create | Creates an auth token in RemasterMedia. |

### Denoise Preset

| Action | Operation | Description |
| --- | --- | --- |
| [List Denoise Presets](actions/list-denoise-presets.md) | read | Retrieves noise reduction presets from RemasterMedia. |

### Mediafile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mediafile](actions/create-mediafile.md) | create | Creates a mediafile in RemasterMedia. |
| [Create Poster](actions/create-poster.md) | create | Creates a poster mediafile in RemasterMedia. |
| [Create Remaster](actions/create-remaster.md) | create | Creates a remastered mediafile in RemasterMedia. |
| [Create Waveform](actions/create-waveform.md) | create | Creates a waveform mediafile in RemasterMedia. |
| [Denoise Mediafile](actions/denoise-mediafile.md) | create | Creates a denoised mediafile in RemasterMedia using a preset. |
| [Denoise Mediafile With Parameters](actions/denoise-mediafile-with-parameters.md) | create | Creates a denoised mediafile in RemasterMedia using direct parameters. |
| [Get Mediafile](actions/get-mediafile.md) | read | Retrieves mediafile details from RemasterMedia. |
| [Get Source Mediafile](actions/get-source-mediafile.md) | read | Retrieves the source mediafile from RemasterMedia. |
| [List Derived Mediafiles](actions/list-derived-mediafiles.md) | read | Retrieves derived mediafiles from RemasterMedia. |
| [List Mediafiles](actions/list-mediafiles.md) | read | Retrieves mediafiles from RemasterMedia. |
| [Process Mediafile](actions/process-mediafile.md) | create | Processes a mediafile in RemasterMedia with action-specific options. |

### Remastering Preset

| Action | Operation | Description |
| --- | --- | --- |
| [List Remastering Presets](actions/list-remastering-presets.md) | read | Retrieves remastering presets from RemasterMedia. |

