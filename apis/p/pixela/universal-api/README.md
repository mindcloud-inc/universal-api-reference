# <img src="https://images.mindcloud.co/apps/icons/pixela_1777903311739.png" alt="Pixela logo" width="28" height="28"> Pixela: Universal API

Pixela is a pixel-based habit and activity tracking API for creating GitHub-like contribution graphs and recording daily quantities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pixela/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pixe.la/
- **Vendor API docs:** https://docs.pixe.la/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Graphs](actions/list-graphs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/list-graphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "a-know"
  }
}'
```

## Actions (24)

### Graph

| Action | Operation | Description |
| --- | --- | --- |
| [Create Graph](actions/create-graph.md) | create | Creates a new graph definition in Pixela. |
| [Delete Graph](actions/delete-graph.md) | delete | Deletes an existing graph definition from Pixela. |
| [Get Graph Definition](actions/get-graph-definition.md) | read | Retrieves a graph definition from Pixela. |
| [List Graphs](actions/list-graphs.md) | read | Retrieves all graph definitions in Pixela. |
| [Update Graph](actions/update-graph.md) | update | Updates an existing graph definition in Pixela. |

### Graph Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Graph Stats](actions/get-graph-stats.md) | read | Retrieves statistics for a Pixela graph. |

### Graph Svg

| Action | Operation | Description |
| --- | --- | --- |
| [Get Graph SVG](actions/get-graph-svg.md) | read | Retrieves a Pixela graph as an SVG diagram. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Add To Pixel](actions/add-to-pixel.md) | update | Adds quantity to today's Pixela pixel using the graph timezone. |
| [Add To Specific Pixel](actions/add-to-specific-pixel.md) | update | Adds quantity to a specific Pixela pixel by date. |
| [Create Multiple Pixels](actions/create-multiple-pixels.md) | create | Creates multiple pixels in a Pixela graph. |
| [Create Pixel](actions/create-pixel.md) | create | Creates a new pixel in a Pixela graph. |
| [Decrement Pixel](actions/decrement-pixel.md) | update | Decrements today's pixel in Pixela using the graph timezone. |
| [Delete Pixel](actions/delete-pixel.md) | delete | Deletes an existing pixel from a Pixela graph. |
| [Get Latest Pixel](actions/get-latest-pixel.md) | read | Retrieves the latest pixel from a Pixela graph. |
| [Get Pixel](actions/get-pixel.md) | read | Retrieves a pixel from a Pixela graph by date. |
| [Get Today's Pixel](actions/get-todays-pixel.md) | read | Retrieves today's pixel from a Pixela graph. |
| [Increment Pixel](actions/increment-pixel.md) | update | Increments today's pixel in Pixela using the graph timezone. |
| [List Graph Pixels](actions/list-graph-pixels.md) | read | Retrieves pixels from a Pixela graph by date range. |
| [Subtract From Pixel](actions/subtract-from-pixel.md) | update | Subtracts quantity from today's Pixela pixel using the graph timezone. |
| [Subtract From Specific Pixel](actions/subtract-from-specific-pixel.md) | update | Subtracts quantity from a specific Pixela pixel by date. |
| [Update Pixel](actions/update-pixel.md) | update | Updates a pixel in Pixela, or creates it if missing. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Pixela. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Pixela. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhook definitions from Pixela. |

