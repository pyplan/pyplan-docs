---
sidebar_position: 2
title: Corporate Connector
sidebar_label: Corporate connector
description: Require MCP connections to come from your organization's corporate AI account, and manage the OAuth clients that identify it.
---

# Corporate Connector

AI tools such as Claude, ChatGPT, or Microsoft 365 Copilot can connect to Pyplan through MCP in two ways:

- **Personal connector**: anyone adds the Pyplan connector to their own AI account, and the tool registers itself automatically. It is simple, but Pyplan cannot tell which account the connection comes from. It may be a personal account, where conversations may be used to train models.
- **Corporate connector**: the administrator of the organization configures the Pyplan connector in the organization's AI account with a **client ID** and a **client secret**. The same pair is loaded in Pyplan. That is how Pyplan knows the connection comes from the organization's account, with its privacy terms.

The client ID and secret only prove *where* the connection comes from. Each person still signs in with their own Pyplan user and sees only what their permissions allow.

## 1. Requiring the corporate connector

Each company has the **Require the corporate connector for MCP** setting, under **AI Management > AI Settings > Availability**. It has a global value, and each company inherits it or sets its own. It is **on by default**.

While it is on:

- The company only accepts MCP connections that use a client loaded and enabled in [MCP Clients](#2-mcp-clients).
- There are no exceptions: the user's role, being an administrator, or the domain of their email do not matter.
- If no client is loaded, or all of them are disabled, nobody can enter the company through MCP. AI Settings shows a warning in that case.

When it is off, the company accepts both personal and corporate connectors.

### When the rule is checked

The rule is checked **when signing in** and **when moving to another company** from the AI tool (`switch_company`, or a tool call that passes another company's `company_id`), not on every call. As a result:

- Turning the setting on does not cut open connections: it applies on the next sign-in or company change.
- Disabling or deleting a client stops new sign-ins and company changes through it. Connections already open stop working when the tool renews its session, within an hour.

### What users see

On the authorization screen, companies that require the corporate connector appear disabled for a connection that does not use it, with the message *"This company only allows connections from the corporate connector. Contact your administrator."*

If the user tries to move to one of those companies from the AI tool, the tool receives an error saying that the company requires the corporate connector, and it relays it to the user.

### What is not affected

- The AI assistant inside Pyplan.
- Personal access tokens.

## 2. MCP Clients

The OAuth clients are managed in **AI Management > MCP Clients**. Access requires the **Can manage MCP clients** permission, granted to the **Super Administrator** role by default. It can be assigned to other roles from the [Permissions by role](/user-guide/security-options) screen.

To create a client, we select **New client** and complete:

| Field | Description |
|-------|-------------|
| **Name** | A name that identifies the organization. |
| **Client ID** and **Client secret** | Leave them empty, or use **Autogenerate**, for Pyplan to generate them. If the same organization uses Pyplan in another environment, we load the same values there, so the organization configures a single connector. |
| **Redirect URLs** | The address the AI tool returns to after signing in. Claude's is preloaded; other tools show theirs when we create the connection (see [Configuring the AI tool](#3-configuring-the-ai-tool)). A client accepts several URLs, so different tools can share it. |
| **Enabled** | Only enabled clients are accepted. |
| **Notes** | Free text. |

After saving, we copy the client ID and secret from **Edit client** and hand them to the administrator of the AI tool through a secure channel: the secret is a password.

Other actions:

- **Regenerate secret**: the previous secret stops working. We update it in the AI tool and in the other environments where the client is loaded.
- **Disable**: cuts the organization's access without losing its configuration. Enabling it again restores it.
- **Delete**: like disabling, but it cannot be undone.

:::info
The secret is stored encrypted. If the environment does not have its encryption key configured, MCP Clients does not save and says so.
:::

## 3. Configuring the AI tool

In every case, the MCP server URL is the Pyplan URL ending in `/ai/mcp`, for example `https://dev.pyplan.com/ai/mcp`. A connector created earlier without a client ID must be removed and created again with it.

### Claude

The organization administrator adds a custom connector in the organization settings of Claude, with the MCP server URL and, in the advanced settings, the client ID and secret. The redirect URL Claude uses, `https://claude.ai/api/mcp/auth_callback`, comes preloaded in MCP Clients.

Claude Code uses the connectors of the claude.ai account it signs in with, so it needs no extra configuration. To add the connector directly in Claude Code instead, we pass the client ID, the secret, and a fixed callback port:

```bash
claude mcp add --transport http pyplan https://<pyplan-url>/ai/mcp \
  --client-id <client-id> --client-secret --callback-port 8765
```

Claude Code asks for the secret, and we add `http://localhost:8765/callback` to the client's redirect URLs.

### ChatGPT

Pyplan is published as a plugin in ChatGPT. The custom OAuth client is set up by an administrator of a ChatGPT **Business** or **Enterprise** workspace, from the Admin Console. The personal setup flow in ChatGPT always registers itself automatically, so it cannot use the corporate connector.

1. In ChatGPT, we open **Admin Console > Plugins > Pyplan** and select **Create from template**.
2. We enter the MCP server URL of our Pyplan environment (for example, `https://<pyplan-url>/ai/mcp`) and select **Next: Authentication**.
3. We turn on **Use advanced settings**.
4. Under **Registration method**, we select **User-Defined OAuth Client**.
5. ChatGPT shows its callback URL. We add it to the client's redirect URLs in [MCP Clients](#2-mcp-clients).
6. We enter the client ID and secret from MCP Clients, and then create and publish the instance for the workspace.

### Microsoft 365 Copilot

The Microsoft 365 administrator adds the MCP server (for example, from Copilot Studio) with **OAuth 2.0** authentication and the **Manual** configuration type:

| Field | Value |
|-------|-------|
| Client ID | The client ID from MCP Clients |
| Client secret | The client secret from MCP Clients |
| Authorization URL | `https://<pyplan-url>/ai/authorize` |
| Token URL | `https://<pyplan-url>/ai/token` |
| Refresh URL | `https://<pyplan-url>/ai/token` |
| Scopes | `pyplan:mcp` |

When the server is added, Copilot generates a redirect URL for that connection, for example `https://global.consent.azure-apim.net/redirect/...`. We add it to the client's redirect URLs in MCP Clients before connecting.

### Other tools

Any MCP client that lets us set our own OAuth client ID and secret can use the corporate connector, with the same URLs as above. A tool that accepts a client ID but no secret cannot use it.

## Summary

- **Require the corporate connector for MCP** is on by default: companies only accept MCP connections that use a client enabled in MCP Clients, without exceptions.
- The rule is checked when signing in and when moving to another company; open connections keep working in their current company.
- Super Administrators manage the clients in **AI Management > MCP Clients**, and load the same client ID and secret in every environment the organization uses.
- The AI tool's administrator configures the connector with that client ID and secret, and we add the tool's redirect URL to the client.
