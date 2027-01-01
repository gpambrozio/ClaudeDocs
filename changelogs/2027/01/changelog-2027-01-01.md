# [Claude docs changes for January 1st, 2027](https://github.com/gpambrozio/ClaudeDocs/tree/2289223fe93680018f7a38debb4c7785e439737a) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/2289223fe93680018f7a38debb4c7785e439737a)]

## Executive Summary
- The server-managed settings docs now explain that the claude.ai editor's "Errors detected in schema" warning can be ignored for documented settings. Admins should save with errors.
- The web quickstart no longer documents the `prompt_url` parameter for prefilling new web sessions.
- The errors reference now links the schema warning to its troubleshooting section.

-----

## Claude Code changes

### Changed documents

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added a table entry for the `Errors detected in schema. Settings may not work as expected.` message in the managed settings editor, linking to the new troubleshooting section. [[line 772](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/errors.md?plain=1#L772)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [server-managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/server-managed-settings.md) [[Source](https://code.claude.com/docs/en/server-managed-settings)]

* Added a new section, "Managed settings editor shows an error for a valid setting". It says you can still save when the editor shows `Errors detected in schema`, because the schema can lag behind Claude Code releases. Click **Save with errors** if the flagged part is a documented setting value or hook event and isn't a duplicate key. Claude Code validates the settings when it loads them. [[lines 105-111](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/server-managed-settings.md?plain=1#L105-L111)] [[Source](https://code.claude.com/docs/en/server-managed-settings#configure-server-managed-settings)]
* This replaces the earlier explanation of the "Update with errors" and "Add with errors" button labels.

#### [web-quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/web-quickstart.md) [[Source](https://code.claude.com/docs/en/web-quickstart)]

* Removed the `prompt_url` parameter from the list of URL parameters that prefill a new web session. [[line 183](https://github.com/gpambrozio/ClaudeDocs/blob/2289223fe93680018f7a38debb4c7785e439737a/docs-md/claude-code/web-quickstart.md?plain=1#L183)] [[Source](https://code.claude.com/docs/en/web-quickstart#pre-fill-sessions)]
