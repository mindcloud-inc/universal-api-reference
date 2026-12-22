# <img src="https://images.mindcloud.co/apps/icons/trint_1774644866773.png" alt="Trint logo" width="28" height="28"> Trint: Universal API

AI transcription and translation platform for converting audio, video, and live conversations into searchable transcripts, exports, captions, and realtime feeds.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trint/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trint.com
- **Vendor API docs:** https://dev.trint.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Export File

| Action | Operation | Description |
| --- | --- | --- |
| [Export Comments as CSV](actions/export-comments-as-csv.md) | read | Exports file comments as CSV from Trint. |
| [Export File as Avid DS](actions/export-file-as-avid-ds.md) | read | Exports a file as Avid DS from Trint. |
| [Export File as DOCX](actions/export-file-as-docx.md) | read | Exports a file as DOCX from Trint. |
| [Export File as EDL](actions/export-file-as-edl.md) | read | Exports a file as EDL from Trint. |
| [Export File as HTML](actions/export-file-as-html.md) | read | Exports a file as HTML from Trint. |
| [Export File as JSON](actions/export-file-as-json.md) | read | Exports a file as JSON from Trint. |
| [Export File as Premiere XML](actions/export-file-as-premiere-xml.md) | read | Exports a file as Premiere XML from Trint. |
| [Export File as Spruce STL](actions/export-file-as-spruce-stl.md) | read | Exports a file as Spruce STL from Trint. |
| [Export File as SubRip SRT](actions/export-file-as-subrip-srt.md) | read | Exports a file as SubRip SRT from Trint. |
| [Export File as Telestream Vantage XML](actions/export-file-as-telestream-vantage-xml.md) | read | Exports a file as Telestream Vantage XML from Trint. |
| [Export File as Text](actions/export-file-as-text.md) | read | Exports a file as text from Trint. |
| [Export File as WebVTT](actions/export-file-as-webvtt.md) | read | Exports a file as WebVTT from Trint. |
| [Export File as XML](actions/export-file-as-xml.md) | read | Exports a file as XML from Trint. |
| [Export Full Transcript as CSV](actions/export-full-transcript-as-csv.md) | read | Exports a full transcript as CSV from Trint. |
| [Export Highlights as CSV](actions/export-highlights-as-csv.md) | read | Exports file highlights as CSV from Trint. |
| [Export Markers as CSV](actions/export-markers-as-csv.md) | read | Exports file markers as CSV from Trint. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Trint. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from your Trint account. |
| [Retrieve Folder](actions/retrieve-folder.md) | read | Retrieves a folder from your Trint account. |

### Push Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Create Push Stream](actions/create-push-stream.md) | create | Creates a new push stream in Trint. |

### Realtime Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime Status](actions/get-realtime-status.md) | read | Retrieves realtime transcript status from Trint. |
| [Start New Realtime Transcript](actions/start-new-realtime-transcript.md) | update | Starts a new realtime transcript in Trint. |
| [Stop Realtime Transcript](actions/stop-realtime-transcript.md) | delete | Stops a realtime transcript in Trint. |

### Scim Group

| Action | Operation | Description |
| --- | --- | --- |
| [List SCIM Groups](actions/list-scim-groups.md) | read | Retrieves SCIM groups from Trint. |

### Scim User

| Action | Operation | Description |
| --- | --- | --- |
| [List SCIM Users](actions/list-scim-users.md) | read | Retrieves SCIM users from Trint. |
| [Search SCIM Users with Filter](actions/search-scim-users-with-filter.md) | read | Finds SCIM users in Trint by filter. |

### Shared Drive

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Drives](actions/list-shared-drives.md) | read | Retrieves shared drives from your Trint account. |
| [Retrieve Shared Drive](actions/retrieve-shared-drive.md) | read | Retrieves a shared drive from your Trint account. |

### Story Export File

| Action | Operation | Description |
| --- | --- | --- |
| [Export Story Builder as DOCX](actions/export-story-builder-as-docx.md) | read | Exports a Story Builder file as DOCX from Trint. |
| [Export Story Builder as EDL](actions/export-story-builder-as-edl.md) | read | Exports a Story Builder file as EDL from Trint. |
| [Export Story Builder as Premiere XML](actions/export-story-builder-as-premiere-xml.md) | read | Exports a Story Builder file as Premiere XML from Trint. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read | Retrieves files from your Trint account. |
| [Retrieve File](actions/retrieve-file.md) | read | Retrieves a file from your Trint account. |
| [Upload and Transcribe](actions/upload-and-transcribe.md) | create | Uploads and transcribes a file in Trint. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Translation](actions/create-translation.md) | create | Creates a new translation in Trint. |
| [Delete Translation](actions/delete-translation.md) | delete | Deletes an existing translation from Trint. |
| [List Translations](actions/list-translations.md) | read | Retrieves translations from your Trint account. |

### Translation Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Translation Languages](actions/list-translation-languages.md) | read | Retrieves translation languages from Trint. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Deregister Webhook Endpoint](actions/deregister-webhook-endpoint.md) | delete | Deregisters a webhook endpoint from Trint. |
| [Register Webhook Endpoint](actions/register-webhook-endpoint.md) | update | Registers a webhook endpoint in Trint. |

