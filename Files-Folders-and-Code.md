# Files, Folders and Code

## Attachments

Attach pictures and up to 10 files per message: text, code, PDF, Word, Excel, PowerPoint,
OpenDocument and RTF. Text is extracted on your PC; nothing is uploaded anywhere.

## Search folders

**Files → Search folders** lets Afiniel search and quote your documents or a code project. You pick
the folder in a Windows dialog. Afiniel only reads these files and keeps its index on your PC.

## Folder access

**Files → Folder access** gives Afiniel chosen rights on a folder you pick:

- **Read**: list, read and find files.
- **Write**: save files, after you approve each change. The old version is kept as a backup.
  Programs and shortcuts are never written. From 1.3.4 (the next release) Afiniel can also change one part of
  an existing file: the approval card shows the exact old and new text, and afterwards the reply
  says how many lines were added and removed.
- **PowerShell**: run commands in that folder. Windows shows every command and asks you each time.

Afiniel cannot delete or move files, and every action is written to an activity log.
Folder access is available in the desktop app only.

## The Code window

In 1.3.3, named code blocks appear under their file names. Console output stays in chat.
Choose **Review code** to draft a review request for the active file, then choose **Ask**.

**Code** opens code from replies as files you can read, edit and copy.

- Run **Python, JavaScript, TypeScript or SQL** with **Ctrl+Enter**. Code runs in a sandbox with no
  network and no access to your files, with a time limit and a **Stop** button.
- **HTML and SVG** get a safe preview.
- The **Build** mode can run code itself to test what it wrote.
