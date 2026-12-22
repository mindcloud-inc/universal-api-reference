# PassKit Event Tickets Universal API Authentication

Every PassKit Event Tickets API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which PassKit Event Tickets connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your PassKit Event Tickets connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [PassKit Event Tickets action](README.md#actions-45) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when PassKit Event Tickets has a default connection or only one valid connection.
