# Afiniel AI and Strata

**Strata** is the engine that runs the models. **Afiniel AI**, in the top bar, is where you control it.

## The Afiniel AI panel

- Whether this PC fits Strata, and which models fit your graphics card.
- **Start**, **stop** or **switch** models.
- The models on this PC with their disk use.
- Pictures, speed settings and web search.

## Starting a model

In 1.3.3, open **Afiniel AI → Strata**, pick a model and press **Review launch plan**. Afiniel
shows the reported model and engine downloads before asking you to start. It checks the model
at the local address Strata reports after launch.
Expand **Launch options** to change context, pictures, port or the optional speed settings.
While a model starts, the launcher shows Strata's current step and any reported percentage.
**Strata log** opens on failure. Select **Copy log** to copy Afiniel's captured output.
The engine log file's location appears when Strata reports it.
what will be downloaded, how big it is and whether it fits. Nothing is downloaded or started until you say yes.

## Strata on another computer

Run Strata on a stronger PC in your network and enter its address under **Afiniel AI**, for example
`http://192.168.1.20:8080`.

## Removing a model

Deleting a model shows exactly which files go and asks you once more. Afiniel never deletes a model
without that confirmation.

## Speed

Speed depends mostly on whether the model fits in your graphics memory plus RAM.

- Afiniel picks speed settings for your PC from Strata's own numbers and shows them in the panel, with a
  switch to turn them off.
- It keeps the start of every prompt the same between turns, so Strata can reuse its work and answer sooner.
- If replies are slow, pick a smaller model: the panel shows which ones fit.

## The Strata terminal

Press **Ctrl+J** (or the **Terminal** button) to open a terminal pane under the chat. It runs only
Strata's own commands, such as `status`, `doctor` or `models list --installed`.

- Commands that only read run at once.
- Anything that changes something asks in a Windows dialog that shows the exact command.
- Interactive commands such as `monitor`, `code` and `serve` are not allowed there.

From 1.3.3, **Copy** copies selected text or all terminal output. **Paste** inserts the first line
of clipboard text at the prompt so you can edit it and press **Enter** when ready. Use
**Ctrl+Shift+C** to copy or **Ctrl+V** to paste. **Ctrl+C** still stops a command when
nothing is selected.

The terminal is available in the desktop app only.
