# Tools and MCP Servers

## Built-in tools

With **Tools** on, the model can use a calculator, the date and time, memory and your earlier chats.

- **Smart tool choice** offers each message only the tools it needs, so replies start faster. It is on
  by default and works instantly on your PC.
- **Tool settings** turns any single tool on or off.

## Web search

Turn on **Search** next to the message box. Search works with no setup through DuckDuckGo: only your
search words leave the PC, and only while Search is on. You can use your own SearXNG server instead.
The **Research** mode turns Search on and cites its sources.

## MCP servers

MCP servers give Afiniel extra tools, such as working with files, Git, a browser or time zones.

- Open the **Catalog** to add checked servers. Each shows its **maker**, **source** and **risk**.
- Afiniel lists only servers that are open source from a known maker, run on your PC, and are pinned
  to a tested version.
- If a server needs something installed first (such as Node or uv), Afiniel installs it for you after asking.
- You can also add your own servers.
- In 1.3.3, when a server's tool refuses a value (for example a country code it names differently),
  Afiniel shows the model what the tool accepts, so it tries again instead of giving up.

## Approvals

Every tool that acts outside the chat asks first:

- **Allow once**
- **Allow in this chat**
- **Always allow**
- **Deny**

Starting a program on your PC always shows the exact command in a Windows dialog, every time.
Servers that change files or act on websites always ask.
