# <img src="https://images.mindcloud.co/apps/icons/morph_1775252705532.png" alt="Morph logo" width="28" height="28"> Morph: Universal API

Use Morph's coding-agent models and subagents to generate embeddings, edit code, search codebases, and compress context.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/morph/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.morphllm.com/
- **Vendor API docs:** https://docs.morphllm.com/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morph/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Code Changes](actions/apply-code-changes.md) | read | Applies code changes with Morph. |
| [Compact Context](actions/compact-context.md) | read | Compacts context with Morph. |
| [Generate Embedding](actions/generate-embedding.md) | read | Generates embeddings with Morph. |
| [Rerank Documents](actions/rerank-documents.md) | read | Reranks documents with Morph. |
| [Search Code With WarpGrep](actions/search-code-with-warp-grep.md) | read | Searches code with Morph WarpGrep. |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies a Morph API key with a fixed embedding request. |

