# [Claude docs changes for December 31st, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965)]

## Executive Summary
- The Compliance API activity reference now documents an optional `scope` field on the `OrgDataExportAccessed` and `OrgDataExportCompleted` events. It tells you whether an export held only the requesting member's own data.
- The description of `scope` on `OrgDataExportStarted` was reworded to match.

-----

## API changes

### Changed documents

#### [compliance](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance.md) [[Source](https://platform.claude.com/docs/en/api/compliance)]

* Added an optional `scope` field (`member_own_data`, `unspecified` or null) to the `OrgDataExportAccessed` activity. [[lines 97301-97307](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance.md?plain=1#L97301-L97307)] [[Source](https://platform.claude.com/docs/en/api/compliance#returns)]
* Added the same optional `scope` field to the `OrgDataExportCompleted` activity. [[lines 97551-97557](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance.md?plain=1#L97551-L97557)] [[Source](https://platform.claude.com/docs/en/api/compliance#returns)]
* Reworded the `scope` description on `OrgDataExportStarted`. It now says `member_own_data` applies when the export holds only the requesting member's own data, and that the field is absent on every other export. [[line 97803](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance.md?plain=1#L97803)] [[Source](https://platform.claude.com/docs/en/api/compliance#returns)]

#### [compliance/activities](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance/activities.md) [[Source](https://platform.claude.com/docs/en/api/compliance/activities)]

* Same `scope` additions to `OrgDataExportAccessed` and `OrgDataExportCompleted`, and the `OrgDataExportStarted` rewording, in both the reference and the curl example response sections. [[lines 97299-97305](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance/activities.md?plain=1#L97299-L97305)] [[lines 277329-277335](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance/activities.md?plain=1#L277329-L277335)] [[Source](https://platform.claude.com/docs/en/api/compliance/activities#returns)]

#### [compliance/activities/list](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance/activities/list.md) [[Source](https://platform.claude.com/docs/en/api/compliance/activities/list)]

* Same `scope` additions to `OrgDataExportAccessed` and `OrgDataExportCompleted`, and the `OrgDataExportStarted` rewording. [[lines 97297-97303](https://github.com/gpambrozio/ClaudeDocs/blob/b0c2bdbda3bf6bf9fe1d89c97f4ac1631e645965/docs-md/api/api/compliance/activities/list.md?plain=1#L97297-L97303)] [[Source](https://platform.claude.com/docs/en/api/compliance/activities/list#returns)]
