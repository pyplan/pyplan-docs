---
sidebar_position: 7
title: Availability
---

# Availability

The **Availability** tab of **AI Settings** controls whether the AI features of Pyplan can be used in a company. In this article we describe how to switch AI off for a company and how to extend that shutdown to every user without exception.

To access it, we open **AI Management**, select **AI Settings** and go to the **Availability** tab. The settings described here are in the **Current company** section, so they apply only to the company we are working in. This page is available to administrators who can manage the AI settings of the platform.

![Availability tab, Current company section](../img/ai-management/availability/availability-current-company.png)

## 1. Switching AI off for a company

The **AI features enabled** switch is on by default. When we switch it off and save:

- The chat with agents is no longer available to the users of the company.
- **Custom Agents** and agents assigned to tasks in processes do not run.
- The company no longer accepts connections through **MCP**.

Other companies are not affected.

:::info
The platform can define a list of **email domains with full access**, intended for support and implementation teams. Users whose email belongs to one of those domains keep access to AI and MCP in a company even when **AI features enabled** is off. The next section describes how to remove that exception.
:::

## 2. Switching AI off for everyone

The **Also turn off for full-access domains** switch removes the exception described above for the current company. It is off by default and only has an effect while **AI features enabled** is off.

With **AI features enabled** off and **Also turn off for full-access domains** on:

- No user of the company can use AI, including those from the full-access domains.
- Nobody can work in the company through MCP. This covers connections that were already open, new connections, the [corporate connector](../mcp/corporate-connector.md) and personal access tokens.
- **Custom Agents** and agents in processes do not run for anyone.
- Saving the documentation of an application keeps the text but does not build its search index, because building it sends the text to the AI provider. The index that existed before is removed.

To switch AI off for everyone:

1. We open **AI Management > AI Settings > Availability**.
2. In **Current company**, we switch **AI features enabled** off.
3. We switch **Also turn off for full-access domains** on.
4. We click **Save**.

:::tip
We can switch **Also turn off for full-access domains** on in advance, while AI is still enabled. It has no effect until **AI features enabled** is switched off.
:::

### What keeps working

- An application that was opened through MCP can still be saved and closed, so no work is lost when AI is switched off in the middle of a session.
- Administrators can still open **AI Settings**, so the shutdown can always be reverted from this tab.

## 3. Protection against accidental reactivation

While **Also turn off for full-access domains** is on, the two switches can only be changed from the **Availability** tab. Saving the settings of the company from the **Agent preferences** tab, or removing its custom settings, keeps both switches as they are.

Every change to either switch is recorded with the user who made it and the date.

## 4. Switching AI back on

1. We open **AI Management > AI Settings > Availability**.
2. In **Current company**, we switch **AI features enabled** on, or switch **Also turn off for full-access domains** off to restore access only for the full-access domains.
3. We click **Save**.

:::warning
The search index of an application's documentation is not rebuilt automatically. After switching AI back on, we save the documentation of each application again to rebuild its index. Until then, agents report that the application has no indexed documentation.
:::
