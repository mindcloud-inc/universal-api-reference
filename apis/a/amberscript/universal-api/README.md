# <img src="https://images.mindcloud.co/apps/icons/amberscript_1775570834129.png" alt="Amberscript logo" width="28" height="28"> Amberscript: Universal API

Upload media, track transcription jobs, and manage glossaries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amberscript/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.amberscript.com
- **Vendor API docs:** https://amberscript.github.io/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Jobs](actions/list-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/list-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Glossary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Glossary](actions/create-glossary.md) | create | Creates a new glossary in Amberscript. |
| [Delete Glossary](actions/delete-glossary.md) | delete | Deletes an existing glossary from Amberscript. |
| [List Glossaries](actions/list-glossaries.md) | read | Retrieves glossaries from your Amberscript account. |
| [Update Glossary](actions/update-glossary.md) | update | Updates an existing glossary in Amberscript. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Job](actions/delete-job.md) | delete | Deletes an existing job from Amberscript. |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves the status of an Amberscript job. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from your Amberscript account. |
| [Request Translated Subtitles](actions/request-translated-subtitles.md) | create | Requests translated subtitles for an existing Amberscript manual captions job. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to create an Amberscript job. |
| [Upload File by URL](actions/upload-file-by-url.md) | create | Uploads a file URL to create an Amberscript job. |

### Job Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export JSON](actions/export-json.md) | read | Retrieves JSON export for an Amberscript job. |
| [Export SRT](actions/export-srt.md) | read | Retrieves SRT subtitle export for an Amberscript job. |
| [Export STL](actions/export-stl.md) | read | Retrieves STL subtitle export for an Amberscript job. |
| [Export TXT](actions/export-txt.md) | read | Retrieves plain text export for an Amberscript job. |
| [Export VTT](actions/export-vtt.md) | read | Retrieves VTT subtitle export for an Amberscript job. |

