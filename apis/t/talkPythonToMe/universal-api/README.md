# <img src="https://images.mindcloud.co/apps/icons/talk-python-to-me_1776450345091.png" alt="Talk Python To Me logo" width="28" height="28"> Talk Python To Me: Universal API

Search Talk Python To Me episodes and transcript content from the public Talk Python search API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/talkPythonToMe/latest
- **Category:** Website & App Building / CMS
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://talkpython.fm
- **Vendor API docs:** https://search.talkpython.fm/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Episodes and Transcripts](actions/search-episodes-and-transcripts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talkPythonToMe/actions/search-episodes-and-transcripts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "python-testing"
  }
}'
```

## Actions (1)

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Episodes and Transcripts](actions/search-episodes-and-transcripts.md) | read | Finds episodes and transcripts in Talk Python To Me. |

