# <img src="https://images.mindcloud.co/apps/icons/assembly-ai_1773587681521.png" alt="AssemblyAI logo" width="28" height="28"> AssemblyAI: Universal API

Speech-to-text, streaming transcription, speech understanding, and LLM Gateway APIs from AssemblyAI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assemblyAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assemblyai.com
- **Vendor API docs:** https://www.assemblyai.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transcripts](actions/list-transcripts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/list-transcripts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Llm Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [Process Speech Understanding](actions/process-speech-understanding.md) | create | Creates speech understanding output from an AssemblyAI transcript. |

### Streaming

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Temporary Streaming Token](actions/generate-temporary-streaming-token.md) | read | Retrieves a temporary streaming token from AssemblyAI. |

### Transcripts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transcript](actions/delete-transcript.md) | delete | Deletes one transcript from your AssemblyAI account. |
| [Get Redacted Audio](actions/get-redacted-audio.md) | read | Retrieves redacted audio details from an AssemblyAI transcript. |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves one transcript from your AssemblyAI account. |
| [Get Transcript Paragraphs](actions/get-transcript-paragraphs.md) | read | Retrieves paragraph segments from an AssemblyAI transcript. |
| [Get Transcript Sentences](actions/get-transcript-sentences.md) | read | Retrieves sentence segments from an AssemblyAI transcript. |
| [Get Transcript Subtitles](actions/get-transcript-subtitles.md) | read | Retrieves subtitle text for an AssemblyAI transcript. |
| [List Transcripts](actions/list-transcripts.md) | read | Retrieves transcript records from your AssemblyAI account. |
| [Search Transcript Words](actions/search-transcript-words.md) | read | Finds keywords in an AssemblyAI transcript. |
| [Transcribe Audio](actions/transcribe-audio.md) | create | Creates a new transcript from a media URL in AssemblyAI. |

