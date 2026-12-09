# Troubleshooting

### "No model running"

Open **Afiniel AI** and start a model, or enter the address of Strata on another PC.

If Strata says it cannot open `dense.txt`, it could not open a file it uses to speed up replies.
In Afiniel 1.3.3, **Review retry with drafting off** shows a launch plan for the same model.
Strata saves the drafting choice for that model, and replies may be slower. Expand **Strata log**
for the original error and engine log path.

### "This PC can't run Strata"

Your graphics card is not one Strata supports. Use Strata on another computer in your network, or an
Afiniel server (see [[Requirements]]).

### The database does not start on a fresh Windows

Install the
[Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe)
and start Afiniel again.

### Replies are slow

Pick a smaller model that fits your graphics card; **Afiniel AI** shows which fit. Long chats can also
slow things down: try **Compact chat** in the **⋯** menu.

### Afiniel is slow to open right after installing

Windows Defender scans a new app the first time it runs. Later starts are faster. If your Windows
profile folder is in OneDrive, starting can take a few seconds longer.

### SmartScreen warns about the installer

The installer is not signed. Click **More info**, then **Run anyway**.

### Search shows "set up"

Search could not reach DuckDuckGo or your SearXNG server. Check your internet connection or the
web search settings in **Afiniel AI**.

### A tool or MCP server fails

The error banner says what went wrong in plain words and offers one fixing button. Check the server, or turn it off,
in **Tool settings**.

### Still stuck?

Ask in the [Discord](https://discord.gg/gYVgvsbApp) or
[open an issue](https://github.com/afiniel/AfinielAgent/issues). Say which version you use
(**Settings → General → About**) and what you see.
