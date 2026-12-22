---
description: Diagnose a broken Apps Batter app and publish a fix as a preview
argument-hint: "<app> [what's wrong]"
---
1. Call the appsbatter MCP `diagnose` tool for the app in "$ARGUMENTS".
2. Read the faults (with stacks), the diff since the last clean version, and the files. Find the cause.
   Files marked `omitted` (images, fonts, very big files) have no content: leave them out of the deploy and they stay as they are.
3. Make the smallest fix, keeping everything else identical. Send only the files you changed.
4. Call `deploy` with `app`, `base_version` (the release number `diagnose` returned) and `promote: false` to publish it as a preview, and give the owner the preview URL and its version number.
5. Only after they confirm it works, call `promote` with `app` and that version number, so the version they tested is the one that goes live (or tell them to tap "Make it live").
