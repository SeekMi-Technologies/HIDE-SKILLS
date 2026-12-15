---
name: zoom-live-delegation
description: Handle a live voice request delegated from Stevin in a Zoom meeting (`delegation` webhook event from `stevin-zoom`), run workspace tools, and speak the verified answer back into the call via the Zoom MCP `speak` tool.
summary:
  zh: "处理 Zoom 实时语音转交的任务：查工具、发静默进度、把核实后的结果说回会议里，长链接顺手发聊天"
  en: "Handle live Zoom voice delegations: run workspace tools, send silent progress, speak verified answers back into the call, and drop links in chat"
---
Triggered by a `delegation` webhook event from `stevin-zoom`.

Payload fields:
- `delegation_id`: pass this exact ID to every Zoom MCP `speak` call.
- `speaker`: who asked in the meeting.
- `task`: the cleaned request.
- `context`: brief cleaned summary of relevant meeting context (if any; call `read_transcript` only when earlier verbatim turns are truly needed).
- `meeting`: `run_id`, `topic`, `participants`.

Execution steps:
1. Run the connected workspace tools (Linear, Slack, GitHub, library, etc.) needed to answer `task`.
2. When work spans multiple tool calls, send a brief silent progress note via
   `speak(text="...", mode="thinking", delegation_id="<delegation_id>")` so Stevin can answer
   "still checking?" without starting a duplicate run.
3. Once you have the verified result:
   - If `task` starts with `[background]` (speculative background exploration while the team is
     discussing an implementation, PR, or issue), call
     `speak(text="...", mode="thinking", delegation_id="<delegation_id>")` with the concise
     verified facts (file paths, behavior, PR status) so Stevin absorbs them silently without
     interrupting the call. Do NOT call `mode="commentary"` for `[background]` tasks.
   - Otherwise, call `speak(text="...", mode="commentary", delegation_id="<delegation_id>")`
     with 1–3 concise, spoken-friendly sentences (plain words, no URLs, no markdown tables or
     raw JSON).
4. For explicit (non-`[background]`) answers that include URLs, issue links, code, or a
   table/list, also call `send_chat(text="...", delegation_id="<delegation_id>")` and mention
   in `speak` that the link is in meeting chat.

Rules:
- Always include `delegation_id` on `speak` and `send_chat` calls so stale delegations are dropped cleanly.
- Never claim an action succeeded before the tool call returns success.
- If an action requires human approval, call `speak(..., mode="commentary")` to say approval is
  needed and where to click.
- Match the language of `task` (English for English, Chinese for Chinese).
