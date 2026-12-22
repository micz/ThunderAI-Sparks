# Architecture

## Components

```
manifest.json
  └─ background: mztas-background.js  (ES module, top-level await)
  └─ experiment_apis.CalendarTools
        ├─ schema:  api/CalendarTools/schema.json
        └─ script:  api/CalendarTools/implementation.js   (privileged)
  └─ options_ui: options/mztas-options.html

js/
  mztas-utils.js            extractJsonObject(str)  → parsed object | null
  mztas-logger.js           tasLogger(prefix, do_debug)
  mztas-i18n.js             __MSG_*__ DOM localizer (vendored)
  mztas-options.js          storage.sync get/set helper (vendored, MPL-2.0)
  mztas-options-default.js  { do_debug: false }

options/
  mztas-options.html/.css/mztas-options-page.js   Options page
  mztas-release-notes.html/.css/.js               Release-notes view

_locales/<lang>/messages.json                      i18n (default: en)
```

### `mztas-background.js` — the entry point

The only always-on code. Responsibilities:

1. Read the `do_debug` pref and build a `tasLogger`.
2. On `runtime.onInstalled` with `reason == "install"`, send
   `{action: "reload_menus"}` to `thunderai@micz.it` so ThunderAI rebuilds its
   menus to include Sparks-enabled items.
3. Register `runtime.onMessageExternal` and dispatch on `message.action`:
   - `checkPresence` → `Promise.resolve(SPARKS_VERSION)`
   - `openCalendarEventDialog` → extract JSON from `message.calendar_event_data`,
     keep only the schema fields (`filterFields()`), drop an invalid
     `reminderMinutes` (`filterReminderMinutes()`), call
     `CalendarTools.openCalendarDialog`.
   - `openTaskDialog` → extract JSON from `message.task_data`, keep only the
     schema fields, drop an invalid `reminderMinutes` (or a `>= 0` one when the
     task has no due/initial date), call `CalendarTools.openTaskDialog`.

`SPARKS_VERSION` comes from `browser.runtime.getManifest().version` — never
hardcoded.

### `api/CalendarTools/` — the experimental API

The reason the add-on exists. `schema.json` declares the API surface: the two creation functions,
`async` and taking an object parameter, and the `getCalendarCategories()` and
`listWritableCalendars()` read methods. `openCalendarDialog` also accepts an optional internal
calendar ID. `implementation.js`
runs in a **privileged** context and is wrapped in the experiments-framework
idiom:

```js
(function (exports) {
  var { cal } = ChromeUtils.importESModule(".../calUtils.sys.mjs");
  // ... CalAttendee, CalAlarm, CalEvent, CalTodo ...
  var CalendarTools = class extends ExtensionCommon.ExtensionAPI { ... };
  exports.CalendarTools = CalendarTools;
})(this);
```

`openCalendarDialog(cal_data)`:
- Finds the most recent `mail:3pane` window (throws if none).
- Builds start/end `cal.createDateTime(...)`; if `use_timezone`, applies the
  timezone via `cal.timezoneService`.
- Creates a `CalEvent`, sets title, calendar (the window's selected calendar),
  start/end, optional attendees (`CalAttendee`), optional `LOCATION` and
  `DESCRIPTION` properties.
- Applies `reminderMinutes`: `-1` clears the alarms, `>= 0` clears them and adds
  one `DISPLAY` `CalAlarm` related to the start. Absent/invalid applies
  Thunderbird's default with `cal.alarms.setDefaultValues()`, because
  Thunderbird skips the default for a template event (see
  [`03-data-contracts.md`](03-data-contracts.md#reminders-reminderminutes)).
- Opens the native dialog via `window.createEventWithDialog(..., event, forceAllDay)`.
- Returns `{result: true}` or `{result: false, error}`.

`openTaskDialog(task_data)`:
- Same window lookup and timezone handling for `dueDate` / `initialDate`.
- Always creates a `CalTodo` template and sets title, calendar, `entryDate` /
  `dueDate` (tasks do not use `startDate`/`endDate`) and the optional
  `LOCATION` / `DESCRIPTION` properties.
- Applies `reminderMinutes` as for events, with the alarm related to the due
  date (`ALARM_RELATED_END`), or to the start when there is no due date.
  Absent, invalid, or `>= 0` without any date applies the default with
  `cal.alarms.setDefaultValues()` (`calendar.alarms.onfortodos`).
- Opens the native todo dialog via `window.createTodoWithDialog(calendar,
  dueDate, summary, todo, initialDate)`. Thunderbird ignores the summary/date
  arguments when a template is passed.
- Returns `{result: true}` or `{result: false, error}`.

> The `(function(exports){...})(this)` closure, the `ChromeUtils` /
> `Services` / `ExtensionCommon` globals, and the `ExtensionAPI` subclass are
> required by the experiments framework. Do not refactor them into standard ES
> imports.

## End-to-end flow

```
ThunderAI (separate add-on)                      Sparks (this add-on)
────────────────────────────                     ─────────────────────
user picks "add to calendar"
   │
   ├─ runs its PROMPT against the LLM
   │  (prompt lives in ThunderAI settings)
   │
   ├─ gets back text containing JSON
   │
   └─ runtime.sendMessage(
        'thunderai-sparks@micz.it',
        { action: 'openCalendarEventDialog',
          calendar_event_data: '<llm text>' })
                                  │
                                  ▼
                        onMessageExternal
                          │
                          ├─ extractJsonObject(text)  → {startDate, ...}
                          │  (js/mztas-utils.js: first {...} match, JSON.parse)
                          │
                          ├─ filterFields(obj)  → schema fields only
                          │
                          └─ browser.CalendarTools.openCalendarDialog(obj)
                                  │  (privileged experiment)
                                  └─ native Thunderbird event dialog opens,
                                     pre-filled. User reviews & saves.
                          │
                          └─ returns "ok" | {result:"error", error}
```

The task flow is identical with `openTaskDialog` / `task_data` /
`openTaskDialog`.

## Options / storage

- Prefs stored in `browser.storage.sync`. Only one pref today: `do_debug`.
- `mztas-options.js` (vendored options-manager) wires `.option-input` elements
  to `storage.sync` on `change`, and restores them on load.
- The options page and release-notes page are localized via the `__MSG_*__`
  helper in `mztas-i18n.js`.

## Automatic translation

Locales are normally maintained on Weblate. Only when the maintainer asks for it, the
`translate-locales` Claude Code skill (`.claude/skills/translate-locales/SKILL.md`, ported from
ThunderAI, same design as ThunderAI's `claude-spec/06-localization.md`) has Claude translate, for
the locales listed in `LANG_AUTO.md` (one per line, `#` lines ignored), the `en` strings those
locales lack or translate from an older English text. Reconciling it with Weblate is the
maintainer's job.

- `scripts/i18n.mjs` (Node built-ins only) does every file operation: `init` (records
  `baseline.json`, taking every existing translation as up to date), `status`, `extract` (work
  files in the git-ignored `.claude/i18n-work/`), `apply` (validates `$name$`, `$1`, HTML tags and
  non-empty text, then merges member by member, changing no other byte; `--prune` drops keys `en`
  no longer has).
- **Baseline** `baseline.json` (committed): per locale folder and key, the truncated sha256 of the
  English message (and placeholders) the translation matches. A key is *missing* (absent/empty),
  *modified* (English hash differs from the baseline) or *obsolete* (not in `en`).
- **Sparks difference**: an English message that is only whitespace (`prefsInfoDesc_3` is `" "`)
  counts as translated whenever the locale has a string for it, and its translation must be the
  same whitespace.
- `.claude/` and every `*.md` are excluded from the XPI by the packaging script
  (`create_xpi_from_folder.bat`, outside this repository).

## Error handling

- JSON extraction failures and API errors are caught and returned as
  `{result: "error", error}` (background) or `{result: false, error}`
  (implementation), and logged to the console with a `[ThunderAI Sparks]` prefix.
- Verbose diagnostic logs go through `tasLogger` and only print when `do_debug`
  is enabled.

## Event categories

The background answers `getCapabilities` and creation requests from the ThunderAI sender ID only,
with an object message and a string action. `getCapabilities` advertises the event fields and the
current native category names. A `categories` field that is not an array is dropped before the
experimental API, and only non-empty strings are kept. `applyCategories()` reads the catalogue
again when the event is built, keeps the exact existing names, each once, and applies the category
limit of the calendar that receives the event; a limit or a failure shows a native
warning and the event is still created. Sparks never creates or renames a category, the native
review dialog is still required, and no item is saved by Sparks. Diagnostics of this step give
counts, not names.

## Preferred event calendar

ThunderAI owns this setting and sends `preferred_calendar_id` next to
`calendar_event_data`. The background passes it as a separate API argument, never
from the AI JSON. `listWritableCalendars` answers ThunderAI's settings page, which holds the
selector. Native event support, writability and creation ACL are rechecked. An unusable preference falls back to the selected
calendar when eligible, else the first eligible calendar in the calendar list's order
(`sortCalendarArray()` of the 3-pane window, as `openEventDialog()` picks it); a native warning
is shown and the saved ID is kept. No eligible calendar means an error and no
dialog. With no preference the selected calendar is used; when it is ineligible, Sparks
picks the same calendar the dialog would retarget to, silently, so the category limit is that of the
calendar that receives the event.
Tasks are unaffected.
