---
description: Publish an Apps Batter app to its people, or unpublish it
argument-hint: "<app> [unpublish]"
---
Call the appsbatter MCP `publish` tool for the app in "$ARGUMENTS" (pass `unpublish: true` if the arguments say unpublish). Publishing opens the app to the people on it and emails everyone not told yet; unpublishing closes it to everyone but the owner and signs people out. If it is refused with SIGN_IN_MODE_OWNER (name + PIN people on an app that signs in by email link), say that only the owner can switch how people sign in, in the app's settings in the dashboard, and stop. Confirm what happened in one sentence.
