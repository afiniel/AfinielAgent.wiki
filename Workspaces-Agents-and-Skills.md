# Workspaces, Agents and Skills

## Workspaces

A workspace groups chats around one project.

- **Shared instructions** that every chat in the workspace follows.
- Up to **10 reference files** that Afiniel can read.
- A choice of **skills** for the workspace.
- Move chats in and out. Deleting a workspace never deletes its chats.
- **Export** a copy to share it with someone else.

## Agents

Agents are saved helpers, each with its own **model**, **instructions**, **thinking budget**, **tools**
and **skills**. Four ready-made agents help you start.

When you start a chat with an agent, the chat keeps a copy of the agent's settings. Editing or deleting
the agent later never changes chats you already had.

## Skills

From 1.3.3, choose **Use in chat** in the Skills window or start a message with a skill name such
as `$code-review`. Afiniel loads that skill before replying and shows it in the reply's tool
activity. The active chat's agent, workspace and tool settings determine which skills you can use.

Skills are instruction packs (a `SKILL.md` file) that Afiniel loads when a task fits, for example a
house style for writing or a checklist for reviews.

- Five skills come built in; turn each on or off.
- **Create** your own, or **import** them as `.md`, `.zip` or a folder.
- **Edit** and **export** them to share.
- Skills are text only. Code in a skill runs only in the offline code sandbox.

In [[Server Mode]], the **Shared library** lets users share copies of workspaces and skills with each other.
