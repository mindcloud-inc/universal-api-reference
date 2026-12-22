# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-1min-ai-48x48_1776886329110.png" alt="1minAI logo" width="28" height="28"> 1minAI: Universal API

Generate AI text, images, audio, video, captions, and code with 1minAI.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/minAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://1min.ai
- **Vendor API docs:** https://docs.1min.ai/docs/api/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Chat with AI](actions/chat-with-ai.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/chat-with-ai/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prompt": "Explain quantum computing in simple terms"
  }
}'
```

## Actions (24)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Upload asset](actions/upload-asset.md) | create | Uploads an asset file to 1minAI. |

### Audio

| Action | Operation | Description |
| --- | --- | --- |
| [Convert text to speech](actions/convert-text-to-speech.md) | create | Creates speech audio from text in 1minAI. |

### Captions

| Action | Operation | Description |
| --- | --- | --- |
| [Generate captions](actions/generate-captions.md) | create | Creates captions and transcripts for video in 1minAI. |

### Chat Response

| Action | Operation | Description |
| --- | --- | --- |
| [Chat with AI](actions/chat-with-ai.md) | create | Creates an AI chat response in 1minAI. |

### Code

| Action | Operation | Description |
| --- | --- | --- |
| [Generate code](actions/generate-code.md) | create | Creates code from a prompt in 1minAI. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create conversation](actions/create-conversation.md) | create | Creates a new conversation in 1minAI. |

### Generated Content

| Action | Operation | Description |
| --- | --- | --- |
| [Check grammar](actions/check-grammar.md) | create | Checks and corrects text grammar in 1minAI. |
| [Expand content](actions/expand-content.md) | create | Creates expanded text content in 1minAI. |
| [Generate advertisements](actions/generate-advertisements.md) | create | Creates advertisement copy drafts in 1minAI. |
| [Generate blog article](actions/generate-blog-article.md) | create | Creates a blog article in 1minAI. |
| [Generate brand voice content](actions/generate-brand-voice-content.md) | create | Creates brand voice content in 1minAI. |
| [Generate comments](actions/generate-comments.md) | create | Creates social media comments in 1minAI. |
| [Generate emails](actions/generate-emails.md) | create | Creates email message drafts in 1minAI. |
| [Generate social media posts](actions/generate-social-media-posts.md) | create | Creates social media posts in 1minAI. |
| [Paraphrase content](actions/paraphrase-content.md) | create | Creates paraphrased text content in 1minAI. |
| [Rewrite content](actions/rewrite-content.md) | create | Creates rewritten text content in 1minAI. |
| [Shorten content](actions/shorten-content.md) | create | Creates shortened text content in 1minAI. |
| [Summarize content](actions/summarize-content.md) | create | Creates bullet-point content summaries in 1minAI. |
| [Translate content](actions/translate-content.md) | create | Creates translated text content in 1minAI. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create image variations](actions/create-image-variations.md) | create | Creates image variations from an uploaded image in 1minAI. |
| [Generate image](actions/generate-image.md) | create | Creates an image from a text prompt in 1minAI. |

### Keyword Research

| Action | Operation | Description |
| --- | --- | --- |
| [Research keywords](actions/keyword-research.md) | create | Finds keyword ideas and metrics in 1minAI. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Generate image prompt](actions/generate-image-prompt.md) | create | Creates text prompts from uploaded images in 1minAI. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate text to video](actions/generate-text-to-video.md) | create | Creates a video from text in 1minAI. |

