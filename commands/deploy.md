---
description: Put the current app (or a file) on Apps Batter, privately
argument-hint: "[file or folder] [--app slug]"
---
Use the appsbatter MCP `deploy` tool to publish $ARGUMENTS (default: the current folder's index.html or the single .jsx file).
Read the files and pass them as `files`. If an app with this name already exists, call `pull` for it first and compare: the owner may have changed it on Apps Batter since these files were written. Then pass `app` and `base_version` (the version number `pull` returned) to add a new version; on `VERSION_MOVED`, pull again, carry your change over to those files and deploy with the new number.
`files` carries text only, at most 200 files: images, fonts and other binary files can't be sent this way. For a folder with
binary files or more than 200 files, make a .zip of it (leave out `node_modules`, `.git`, `.env` files and keys) and ask the owner to upload that on their Apps Batter dashboard (a new app: Add an app; a new version: the app's page).
A version can be refused (`SECRET_FOUND`, `HIDDEN_CODE`, `HARMFUL_CODE`): fix what the `fix_hint` names and deploy again. A `REVIEW_PENDING` note means it is saved but waits for a check by Apps Batter before other people get it; tell the owner, don't work around it.
Afterwards, show the private URL and the preview URL, summarize any scan findings and preflight `fix_hint`s in plain words, and offer to fix them.
