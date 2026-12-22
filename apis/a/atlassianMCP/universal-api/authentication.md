# Atlassian MCP Universal API Authentication

Every Atlassian MCP API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which Atlassian MCP connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your Atlassian MCP connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [Atlassian MCP action](README.md#actions-27) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when Atlassian MCP has a default connection or only one valid connection.
