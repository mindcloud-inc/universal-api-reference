# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-moderationapi-com-48x48_1778255425341.png" alt="Moderation API logo" width="28" height="28"> Moderation API: Universal API

Analyze and moderate text, images, audio, video, authors, review queues, moderation actions, and wordlists with the Moderation API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moderationAPI/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moderationapi.com
- **Vendor API docs:** https://docs.moderationapi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Moderation API. |

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Create A New Author](actions/create-a-new-author.md) | create | Creates a new author in Moderation API. |
| [Delete An Author](actions/delete-an-author.md) | delete | Deletes an author from Moderation API. |
| [Get Author Details](actions/get-author-details.md) | read | Retrieves author details from Moderation API. |
| [List Authors](actions/list-authors.md) | read | Retrieves authors from Moderation API. |
| [Update Author Details](actions/update-author-details.md) | update | Updates author details in Moderation API. |

### Moderation Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create An Action](actions/create-an-action.md) | create | Creates a moderation action in Moderation API. |
| [Delete An Action](actions/delete-an-action.md) | delete | Deletes a moderation action from Moderation API. |
| [Execute Moderation Action](actions/execute-moderation-action.md) | create | Executes a moderation action in Moderation API. |
| [Get An Action](actions/get-an-action.md) | read | Retrieves a moderation action from Moderation API. |
| [List Moderation Actions](actions/list-moderation-actions.md) | read | Retrieves moderation actions from Moderation API. |
| [Update An Action](actions/update-an-action.md) | update | Updates a moderation action in Moderation API. |

### Moderation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Audio](actions/analyze-audio.md) | create | Submits audio to Moderation API for analysis. |
| [Analyze Image](actions/analyze-image.md) | create | Submits an image to Moderation API for analysis. |
| [Analyze Object](actions/analyze-object.md) | create | Submits an object to Moderation API for analysis. |
| [Analyze Text](actions/analyze-text.md) | create | Submits text to Moderation API for analysis. |
| [Analyze Video](actions/analyze-video.md) | create | Submits a video to Moderation API for analysis. |
| [Submit Content For Moderation](actions/submit-content-for-moderation.md) | create | Submits content to Moderation API for moderation. |

### Queue Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Queue Items](actions/get-queue-items.md) | read | Retrieves review queue items from Moderation API. |
| [Resolve A Queue Item](actions/resolve-a-queue-item.md) | update | Resolves a review queue item in Moderation API. |
| [Unresolve A Queue Item](actions/unresolve-a-queue-item.md) | update | Unresolves a review queue item in Moderation API. |

### Review Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Get A Queue](actions/get-a-queue.md) | read | Retrieves a review queue from Moderation API. |
| [Get Queue Statistics](actions/get-queue-statistics.md) | read | Retrieves review queue statistics from Moderation API. |

### Word

| Action | Operation | Description |
| --- | --- | --- |
| [Add Words To Wordlist](actions/add-words-to-wordlist.md) | create | Adds words to a wordlist in Moderation API. |
| [Remove Words From Wordlist](actions/remove-words-from-wordlist.md) | delete | Removes words from a wordlist in Moderation API. |

### Wordlist

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embedding Status](actions/get-embedding-status.md) | read | Retrieves wordlist embedding status from Moderation API. |
| [Get Wordlist](actions/get-wordlist.md) | read | Retrieves a wordlist from Moderation API. |
| [List Wordlists](actions/list-wordlists.md) | read | Retrieves wordlists from Moderation API. |
| [Update Wordlist](actions/update-wordlist.md) | update | Updates a wordlist in Moderation API. |

