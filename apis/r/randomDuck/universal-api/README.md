# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785424329293.png" alt="Random Duck logo" width="28" height="28"> Random Duck: Universal API

Read random duck image metadata, direct duck media, available filenames, and HTTP-status duck images from random-d.uk.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/randomDuck/latest
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://random-d.uk/
- **Vendor API docs:** https://random-d.uk/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Duck GIF by Number](actions/get-duck-gif-by-number.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-duck-gif-by-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "num": 1
  }
}'
```

## Actions (7)

### Duck

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Duck](actions/get-random-duck.md) | read |  |
| [Get Random Duck (Quack)](actions/get-random-duck-quack.md) | read |  |

### Duck Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Ducks](actions/list-available-ducks.md) | read |  |

### Duck Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Duck GIF by Number](actions/get-duck-gif-by-number.md) | read |  |
| [Get Duck Image by Number](actions/get-duck-image-by-number.md) | read |  |
| [Get HTTP Status Duck](actions/get-http-status-duck.md) | read |  |
| [Get Random Duck Image](actions/get-random-duck-image.md) | read |  |

