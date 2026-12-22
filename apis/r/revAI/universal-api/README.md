# <img src="https://images.mindcloud.co/apps/icons/rev_1773938011065.jpeg" alt="Rev AI logo" width="28" height="28"> Rev AI: Universal API

Rev AI provides speech-to-text transcription and transcript intelligence APIs for prerecorded audio.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/revAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rev.ai
- **Vendor API docs:** https://docs.rev.ai

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revAI/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Rev AI. |

### Captions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Captions](actions/get-captions.md) | read | Retrieves captions from Rev AI. |
| [Get Translated Captions](actions/get-translated-captions.md) | read | Retrieves translated captions from Rev AI. |

### Customvocabulary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Vocabulary](actions/create-custom-vocabulary.md) | create | Creates a custom vocabulary in Rev AI. |
| [Delete Custom Vocabulary](actions/delete-custom-vocabulary.md) | delete | Deletes a custom vocabulary from Rev AI. |
| [Get Custom Vocabulary](actions/get-custom-vocabulary.md) | read | Retrieves a custom vocabulary from Rev AI. |
| [List Custom Vocabularies](actions/list-custom-vocabularies.md) | read | Retrieves custom vocabularies from Rev AI. |

### Sentimentanalysisjob

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sentiment Analysis Job](actions/delete-sentiment-analysis-job.md) | delete | Deletes a sentiment analysis job from Rev AI. |
| [Get Sentiment Analysis Job](actions/get-sentiment-analysis-job.md) | read | Retrieves a sentiment analysis job from Rev AI. |
| [List Sentiment Analysis Jobs](actions/list-sentiment-analysis-jobs.md) | read | Retrieves sentiment analysis jobs from Rev AI. |
| [Submit Sentiment Analysis Job](actions/submit-sentiment-analysis-job.md) | create | Creates a sentiment analysis job in Rev AI. |

### Sentimentanalysisresult

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sentiment Analysis Result](actions/get-sentiment-analysis-result.md) | read | Retrieves a sentiment analysis result from Rev AI. |

### Topicextractionjob

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Topic Extraction Job](actions/delete-topic-extraction-job.md) | delete | Deletes a topic extraction job from Rev AI. |
| [Get Topic Extraction Job](actions/get-topic-extraction-job.md) | read | Retrieves a topic extraction job from Rev AI. |
| [List Topic Extraction Jobs](actions/list-topic-extraction-jobs.md) | read | Retrieves topic extraction jobs from Rev AI. |
| [Submit Topic Extraction Job](actions/submit-topic-extraction-job.md) | create | Creates a topic extraction job in Rev AI. |

### Topicextractionresult

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic Extraction Result](actions/get-topic-extraction-result.md) | read | Retrieves a topic extraction result from Rev AI. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a transcript from Rev AI. |
| [Get Translated Transcript](actions/get-translated-transcript.md) | read | Retrieves a translated transcript from Rev AI. |

### Transcriptionjob

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transcription Job](actions/delete-transcription-job.md) | delete | Deletes a transcription job from Rev AI. |
| [Get Transcription Job](actions/get-transcription-job.md) | read | Retrieves a transcription job from Rev AI. |
| [List Transcription Jobs](actions/list-transcription-jobs.md) | read | Retrieves transcription jobs from Rev AI. |
| [Submit Transcription Job](actions/submit-transcription-job.md) | create | Creates a new transcription job in Rev AI. |

### Transcriptsummary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcript Summary](actions/get-transcript-summary.md) | read | Retrieves a transcript summary from Rev AI. |

