# Thinking Modes

Afiniel Intelligence has six modes. Each one sets how deeply Afiniel thinks and which tools it keeps ready.

## Auto

Since 1.3.3, new chats use **Auto**. Afiniel picks the mode for each message by itself: code goes to
Build, errors to Investigate, security questions to Security, recent facts to Research and
explanations to Explain. Greetings and short everyday questions are answered right away, without
thinking first. A short reply such as 2 or yes keeps the mode of the message before it. The Auto
card shows which mode it picked for your last message.

From 1.3.4 (the next release) Auto weighs every clue in the message and looks at attached files too: attach a code
file and say "Fix this", and it picks Build; attach a log file and it picks Investigate. Models that
write their thinking inside the answer now show it live in the folded Reasoning section.

To choose a mode yourself, open **Choose a mode yourself** under Auto. Picking a mode turns Auto off
for that chat.

| Mode | Best for |
| --- | --- |
| **Everyday** | Quick, friendly answers. The default. |
| **Explain** | Learning something step by step. |
| **Build** | Writing, fixing and testing code. Keeps the code sandbox ready. |
| **Investigate** | Deep analysis and finding causes. |
| **Research** | Web search with cited sources. Turns Search on. |
| **Security** | Defensive reviews and hardening of systems you own. |

## Thinking budget

Models that reason before they answer get a **thinking budget** per mode, in tokens or seconds. A
bigger budget can give better answers to hard questions but takes longer. Change it for one chat in
**Chat settings**.

## Security mode

Security mode helps you review and harden what you own or are allowed to test. It does not help write
working malware, break into systems or steal data.
