# <img src="https://images.mindcloud.co/apps/icons/murf-dub_1774361549035.png" alt="Murf Dub logo" width="28" height="28"> Murf Dub: Universal API

Create, track, and manage dubbed media jobs and projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/murfDub/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dub.murf.ai
- **Vendor API docs:** https://murf.ai/api/docs/capabilities/dubbing

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Destination Languages](actions/list-destination-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/murfDub/actions/list-destination-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Dub

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dubbing Job With Project ID](actions/create-dubbing-job-with-project-id.md) | create | Creates a dubbing job in Murf Dub from a project. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dubbing Job](actions/create-dubbing-job.md) | create | Creates a dubbing job in Murf Dub. |

### Languages

| Action | Operation | Description |
| --- | --- | --- |
| [List Destination Languages](actions/list-destination-languages.md) | read | Retrieves destination languages from Murf Dub. |
| [List Source Languages](actions/list-source-languages.md) | read | Retrieves source languages from Murf Dub. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dubbing Project](actions/create-dubbing-project.md) | create | Creates a dubbing project in Murf Dub. |
| [List Dubbing Projects](actions/list-dubbing-projects.md) | read | Retrieves dubbing projects from Murf Dub. |
| [Update Dubbing Project](actions/update-dubbing-project.md) | update | Updates a dubbing project in Murf Dub. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dubbing Job Status](actions/get-dubbing-job-status.md) | read | Retrieves a Murf Dub job status. |

