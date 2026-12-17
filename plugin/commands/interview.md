---
description: "Prepare an examiner interview agenda and prep memo"
argument-hint: "[application number, or omit to use the open matter]"
---

Application: the number given with this shortcut (if none was given, use the matter already open in this conversation; if none, ask).

Use the examiner-interview-prep skill. Confirm the interview objective with me first, then produce the agenda and the internal prep memo with fallback positions and concession limits. When a frozen plan revision exists, the agenda comes from `oa_response_plan_get` with `scope="interview_agenda"`; otherwise it is a markdown working draft. Do not host-roll a Word file.
