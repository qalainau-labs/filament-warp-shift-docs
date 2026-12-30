# Changelog

All notable changes to `qalainau/filament-warp-shift` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.20.2] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Fixed

- **Undo import** for clock-ins now leaves days that changed after the import as they are, and tells you how many it left.
- **Moving or swapping shifts** on a roster that someone else had changed in the meantime could save only one of the two cells, and a shift was lost. A drag, a swap, and a cut with its first paste are now saved together or not at all: when one of the cells has changed, all of them go back to what is on the roster, and the roster says so.
- A shift typed while the change before it was being saved could overwrite one that someone else had just saved in the same cell. It is now refused, with a message.
- **Undo** and **Redo** on the roster could put an old shift back over one that someone else had typed since. A change that wasn't saved because someone else was first is no longer in the undo list, and a cell that someone else changed later is left as it is, with a message.
- A save sent to the roster by hand, with a value of the wrong type, is now refused instead of ending in a server error.

## [1.20.1] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- **My shifts** showed only Sundays in red. The holidays of the roster (`holidays()`, `useWarpDatePicker()` and its company days off) are now red there too.

## [1.20.0] - 2026-12-27

Run `php artisan migrate` after this update. The calendar addresses that people already use keep working, before and after the migration.

### Security

- The secret part of a calendar address made with **Get a new address** is no longer stored as plain text. The table `warp_shift_calendar_feeds` keeps a hash to find the address and a value encrypted with your `APP_KEY` to show it again, so a copy of the database alone does not open anyone's calendar. The new migration `update_warp_shift_calendar_feeds_hide_tokens` converts the saved addresses. Until you run it, everything works as before and new addresses are still stored as plain text.

### Changed

- The column `token` of `warp_shift_calendar_feeds` is empty after the migration; `token_hash` holds the SHA-256 of the token.
- If you replace `APP_KEY` without keeping the old one in `APP_PREVIOUS_KEYS`, the next time a person opens the address they get a new one, and the old one stops working.
- To go back to an earlier version, roll this migration back first (`php artisan migrate:rollback`); it restores the addresses.

## [1.19.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- The calendar address of a person you soft-deleted, or who can no longer open the panel, stops working.
- Text that a spreadsheet would run as a formula is now copied from the roster as text, with a `'` in front. Numbers, amounts and units are copied as before, and when you copy a single cell only text that starts with `=` or `@` is changed, and pasting back into Warp gives the original text.

### Changed

- When the people on the roster are the users who sign in, their calendar address now answers 404 while `canAccessPanel()` is false for every panel with Warp Shift.

## [1.18.0] - 2026-12-25

### Changed

- **Staff needed** and **Closed days** write only the rows you added, changed or removed. Rows a colleague added while you had the window open stay. If a colleague changed or removed the same row, nothing is saved, a message says so and your typing stays in the window.
- The budget, the request window, the availability windows (yours and a colleague’s), your own request form and the staff-needed box for one day no longer put back what someone else changed after you opened them. A value you did not change is left as it is; if you both changed the same one, nothing is saved and a message says so.
- A notification that cannot be sent (publishing, reminders, swaps, open shifts, declined requests) no longer stops the others or raises an error; it is reported to your error log. If a reminder reached nobody, `warp-shift:remind` does not record that day as sent.

### Fixed

- Counting the leave already taken (leave rules) failed with an SQL error when the database connection uses a table prefix.

## [1.17.0] - 2026-12-25

### Changed

- A shift code that is still used by a published version, a request, a swap, an open shift or a “Staff needed” row can no longer be deleted; before, only codes in a current roster were protected. Deleting such a code made those days disappear from the published shifts and hour totals. The **Delete** button is grayed out and says why, and `$code->delete()` (also from a bulk action) throws a `ShiftException`. To stop using a code, turn off **Active**. If your own code really has to remove one, use `$code->deleteQuietly()`.
- The **Key** of a shift code that a published version uses can no longer be changed. Changing it made those days disappear from the published shifts and hour totals. The field is grayed out and says why, and `$code->update(['key' => …])` throws a `ShiftException`. The label, name, times and **Active** can be changed as before, and so can a key that was never published. If your own code really has to change such a key, use `$code->updateQuietly()`.

## [1.16.0] - 2026-12-19

### Added

- Closed days: mark a day as closed for one roster (a ward or a shop) under **More → Closed days**, with an optional reason. No one is needed that day: every staff-needed row is cleared, including numbers returned by your app's `requirements()`. Auto-fill leaves the day empty, and the column is shaded gray. Apps that already store closing days can return them per scope with `->closedDays(fn ($from, $to, $scope) => [...])`, and code can use `RosterPlan::closeDay()`, `reopenDay()` and `closedDays()`. Run `php artisan migrate` after updating (new table `warp_shift_closed_days`).

## [1.15.0] - 2026-12-17

### Added

- The `get-roster` MCP tool now lists each person's skills (key, display name and expiry date if any), so an AI agent can pick someone who has the right skill, such as a shift leader, when it looks for cover.

### Changed

- When a shift starts before the previous one ends, the rest rule now says “Starts 2.3 h before the previous shift ends (min 11 h rest)” instead of “Only -2.3 h rest before this shift”, in the roster and in the MCP tools.

## [1.14.1] - 2026-12-17

### Fixed

- The MCP tools now also put their data (staff keys and names, shifts, cover candidates, preview changes) in the text result, not only in the structured result. AI clients that read only the text before saw just a count such as “18 staff shown”, so they could not find anyone by key and failed to preview changes. The staff fields now say that they take the staff key, not the name.

## [1.14.0] - 2026-12-17

### Added

- Optional MCP tools for reading and checking rosters, finding cover, and previewing then saving draft shifts with permission, tenant and revision checks.

## [1.13.1] - 2026-12-13

### Fixed

- The calendar of the “Starting on” date in the availability form (My shifts and the roster) and of the “Until” date in “Collect requests” now closes when you pick a day. Before, it stayed open over the fields below until you clicked somewhere else.

## [1.13.0] - 2026-12-10

### Added

- `Roster::skillLabels()` accepts display names or translation closures for skill keys in rule messages, explanations, expiry notices and row search, while evaluation and stored data keep the keys.

### Fixed

- Approving cover or a swap for a night on the last day of the period now also moves the following days (for example the rest day after the night) that fall in the next period's roster. Before, they stayed with the original person in next month's roster. If the next roster is published, it gets a new version with the change; if it is still a draft, the draft changes.
- The “Post as an open shift” link no longer shows in the staff-needed menu for a day that has passed (posting it was refused anyway).
- Long items in the “More” menu on the roster, such as “Copy from the previous period”, now wrap onto a second line instead of being cut off.
- German: the menu item for requests and swaps is shorter (“Wünsche & Tausch”) so it fits in the sidebar. French: the save status is shorter (“Tout est enregistré”).

## [1.12.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.11.2] - 2026-12-05

### Removed

- The `?` keyboard shortcuts list (`->warpShortcutHelp()`, added in 1.11.0) is removed. If you added `->warpShortcutHelp()` to a panel, delete that line. `data-warp-shortcut` attributes on your own elements do nothing and can stay or go.

## [1.11.1] - 2026-12-05

### Fixed

- With both `->confirmPublishWithErrors()` (or `->blockPublishWithErrors()`) and `->lateChangeNotice()`, the list of late changes in the Publish dialog showed raw HTML code instead of the list. Each line is shown and can be clicked again.
- German, French, Spanish, Italian and Brazilian Portuguese: the line for a short shift in the Publish dialog no longer says “1 Personen” (and the same in the other four languages) when one person is scheduled.

## [1.11.0] - 2026-12-05

### Added

- Check before publishing (opt-in): `->confirmPublishWithErrors()` lists the rule errors and short shifts still on the roster when you press Publish and asks “Publish anyway” or “Go back”; `->blockPublishWithErrors()` refuses to publish until they are fixed (checked again on publish). Click a line to go to that day and person. Both take a closure per ward or shop and `shortages: false`; `Rule::warnOnPublish()` keeps a rule red on the roster but lets it through. Without them, publishing is unchanged.
- Notifications through any Laravel channel (opt-in): `FilamentWarpShiftPlugin::make()->notificationChannels(['database', 'mail', 'vonage'])`, or a closure that chooses per person and per kind (`$notification->kind`: `published`, `changed`, `swap`, `swap_waiting`, `request_declined`, `open_shift`, `open_shift_claimed`, `reminder`). Built-in SMS (Vonage) and Slack messages from `$notification->text()`, `notificationMessage('line', fn ...)` for other channels; people without an address for a channel are skipped. Without the option, notifications go to the database and mail as before.
- Skills that expire: `skills()` can return `['leader' => '2027-03-31']` (the last valid day, a date object or null) next to plain names. From the next day the person no longer counts for that skill in `RequiredSkill`, `Together`, `NotTogether`, auto-fill, open shifts and "Why this person?", on the server and in the browser. `->skillExpiry(warnDays: 30)` adds a header button that lists the skills ending soon or just ended. Rosters that return plain names are unchanged.
- Published versions (opt-in): `->publishHistory()` adds **More → Published versions**: every published version with its time, publisher and number of people changed, **Compare with previous** (cell by cell: code, place, times, note) and **Restore to draft** (the draft becomes exactly that version; staff see it only after you publish again). No migration: it reads the versions publishing already keeps.
- Late changes (opt-in): `->lateChangeNotice(days: 14, reasons: [...])`. Publishing a change to a day less than `days` ahead lists those changes in the Publish dialog and requires a reason; each one is stored with its version, reason and publisher (new table `warp_shift_late_changes`, run `php artisan migrate`), listed in **More → Late changes** and returned by `RosterEvaluation::lateChanges()`. The people affected get a `late_change` notification with the reason instead of the usual one. Without the option, publishing is unchanged.
- Live updates (opt-in): `FilamentWarpShiftPlugin::make()->broadcastChanges()`. When the app has Laravel broadcasting (Reverb, Pusher…) and Echo on the panel, a saved change appears on the screens of others who have the same roster open within a second instead of up to 20 seconds. Only the roster id and revision are broadcast, on a private channel the plugin authorizes (roster access and tenant); the page fetches the cells through Livewire. The 20-second check stays as the fallback; a broadcasting error never fails a save. No new dependency.
- `RosterPlan::replace()` and `merge()` also accept cells of people borrowed from another roster for the period.
- Keyboard shortcuts list (opt-in): with `$panel->warpShortcutHelp()`, pressing `?` on any page of the panel (not while typing in a field) opens one list of the keys that work there, grouped by the Warp components on the page, in the user's language. Mark your own keys with `data-warp-shortcut="Mod+S" data-warp-shortcut-label="Save"`. With several Warp plugins installed there is still one list. Without the call, pages are unchanged.
- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

### Fixed

- Importing a roster from a CSV file whose first line is a title (a line without commas, such as “December roster”) read the whole file as one column. The separator (tab, comma or semicolon) is now chosen from the first 20 non-empty lines; files whose first line has a separator are read as before.

## [1.10.0] - 2026-12-03

### Added

- When Warp Audit is installed, publishing the roster is recorded as one named operation (`warp-shift.publish`) instead of many separate changes.
- When Warp Audit is installed, saving roster changes is recorded as one named operation (`warp-shift.save`) instead of many separate changes.

## [1.9.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

### Fixed

- With Warp SaaS installed, a staff member's shift subscription (`.ics`) now reads each roster inside that roster's company. Before, the roster's `places()` closure was called without a company: in strict mode the feed failed with an error, otherwise the place names were missing. Rosters without a tenant, and apps without Warp SaaS, work as before. Shifts from a company that has been deleted are left out of the feed.

## [1.8.3] - 2026-11-30

### Fixed

- **`whenIdle()` now waits for the staff search**: right after you typed in “Find staff or a code”, `whenIdle()` resolved before the rows were filtered (the search waits 150 ms), so a browser test could read every row. `whenIdle()` now waits for the debounce of a field you just typed into (plus 100 ms; 150 ms after other keys and clicks).
- `whenIdle()` also waits for a text field bound with `wire:model.live` and no debounce of its own (such as a Filament filter with `deferFilters(false)`): Livewire waits 150 ms before sending what you typed, and `whenIdle()` could resolve before that.

## [1.8.2] - 2026-11-28

### Fixed

- **The cost in the status bar no longer slips under the toolbar buttons on medium screens**: at 1280px wide in a long language (French, German) the toolbar buttons' labels took the width the status bar needed, so the cost (“Coût salarial … / budget …”) ran under the next button's text and the rule-violation count was cut off. At 1365px and narrower the toolbar buttons now show only their icon (the name stays in the tooltip and for screen readers). From 1366px up nothing changes.

## [1.8.1] - 2026-11-27

### Fixed

- The plugin's stylesheet no longer hides the Filament sidebar on desktop screens until the page's JavaScript has loaded. Its `[x-cloak]` rule now only matches the valueless `x-cloak` that the roster uses, like Filament's own.

## [1.8.0] - 2026-11-26

### Added

- `Roster::costWidth()` keeps room for the labour cost in the bar above the roster (`->costWidth('11rem')` or pixels). Without it the cost gives way first on a short line and could end as "Labour cost …" with the amount cut off (for example in Japanese at 1280px). With it, the save state gives way instead. Not set by default, so nothing changes until you use it.

### Fixed

- **Cells and notes of a roster keep a fixed order**: the cells of a roster are now read by date, then ID, so `RosterPlan::cells()` and the notes come back in the same order every time on PostgreSQL.
- **"Apply a template" with no templates**: the window opened with an empty Template list and nothing to choose. It now stays closed and tells how to make one (More → Save as template). Templates of another team do not count.

## [1.7.2] - 2026-11-26

### Fixed

- Open shifts on My shifts, and open shifts, swaps and requests in the shift inbox, now break ties on the date by ID. Before, rows on the same day could come back in a different order on PostgreSQL each time the page was opened, and which rows made it under the list limit (100–300) could change.

## [1.7.1] - 2026-11-24

### Fixed

- Shift code chips and day timeline bars now use dark enough text on light code colours (for example green `#22c55e` or yellow): the text keeps the code's hue with its lightness capped, reaching at least 4.5:1 in light mode. Dark mode is unchanged. Browsers without CSS relative colours keep the previous colour.
- French and Italian no longer put a plural noun after a single count in **Seen by N of M** and the Find staff count (French read « Lu par 1 employés sur 18 », now « Vu par 1 sur 18 employés »). Spanish no longer reads « Se muestran 1 de 18 personas ». Japanese now reads 確認済み 1 / 18 人.
- Sentences with a count now use the singular for one in every language: copy and template notices (**Copied 1 cell from October 2026**, was “1 cells”), the drag overwrite confirmation, the import and clock-in import summaries, the draft comparison (**1 rule break · 1 warning**), the auto-fill “…and 1 more day short” line, the leave left in My shifts, and the “why this person” explanations (**D once this period**, **The only “Nurse” on D this day**). The file import summary now reads **People: 12 · Days: 30**. French reads « 1 case copiée depuis octobre 2026 » and Traditional Chinese names open shifts 招募不足的班次.
- On narrow screens, the rule break and warning count in the roster's status line is no longer pushed past the right edge in long languages (French « 5 avertissements », Spanish); the save status shortens with “…” first, and the labour cost line no longer widens the row.
- The roster's **Find staff or a code** box is wider, so the hint is no longer cut off in German, French, Spanish, Italian, Portuguese and Japanese. The clear button reads **Clear search**; Japanese and Korean word the highlight as a current state (シフト A を強調表示中).

## [1.7.0] - 2026-11-23

### Added

- Optional `Roster::twoShiftsPerDay()` lets a day hold two work codes (`E+L`), with separate colours, time bands and calendar events, and both codes counted in rules and coverage.

- Drag a selected cell or rectangle by its border to move shifts, swap single cells or confirm range overwrites. Preview the destination, cancel with Escape and undo the whole move at once; pinned cells and hidden rows are protected.
- Daily **I can work these hours** requests, including split hours, with roster hints and daily availability overrides for auto-fill and rule evaluation. Run the new requests times migration before using them.

- Copy the previous draft period by nth weekday or date, and save, apply or delete tenant-specific roster templates from More. Copies use the usual save and Undo path; `RosterPlan::copyFrom()` provides the same mapping in code. Run the new templates migration before using templates.
- Find staff by name, description, group or skills, or highlight an exact shift code. Selection, clipboard operations and fill handles use visible rows while coverage still counts everyone.

- Optional `FilamentWarpShiftPlugin::make()->acknowledgements()`: staff confirm published shifts in My shifts with **I've seen them**. Only people whose shifts changed need to confirm again after Publish changes. Managers can see **Seen by 12 of 15**, who has not confirmed, and confirmation times. Run the new migration before enabling it.

### Changed

- `warp_shift_assignments` now has nullable `second_code_id`. Run migration `update_warp_shift_assignments_second_code` before enabling two shifts per day.
- New table `warp_shift_acknowledgements` (migration `update_warp_shift_add_acknowledgements_table`) for `acknowledgements()`.
- New table `warp_shift_templates` (migration `update_warp_shift_templates_table`) for roster templates.
- `warp_shift_requests` now has nullable `starts_at`, `ends_at`, `second_starts_at` and `second_ends_at` (migration `update_warp_shift_requests_times`) for **I can work these hours** requests.
- These are new migrations only; existing migrations are unchanged. Run `php artisan migrate`.

### Fixed

- **The roster's print time follows the panel's time zone**: the "Printed at" time on the print view of the roster was shown in the app's UTC. It now uses the panel's time zone.
- **"Today" follows the panel's timezone**: the roster's today column, the month it opens on, the Today button (and "this period"), My shifts, the inbox, leave and request deadlines, open shifts, swaps, reminders, and the late / no clock-in judgement of `RosterEvaluation` decided "today" and "now" with the app's timezone (UTC). With a panel in `America/New_York`, after midnight UTC the roster already showed tomorrow. They now use Filament's timezone (`FilamentTimezone`, e.g. `Filament::getTimezone` / `FilamentTimezone::set()`), like Scheduler. The calendar feed's `TZID` also follows it.

## [1.6.1] - 2026-11-20

### Fixed

- **Console error `warpShiftRoster is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpShiftRoster is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.
- **Copying cells**: a cell whose text contains a lone carriage return (`\r`, e.g. text that came from an old Mac file) is now quoted when copied, so pasting it into Excel or Google Sheets no longer splits it into extra rows.

## [1.6.0] - 2026-11-15

### Added

- The shift codes list also asks your app's policy (`viewAny`) when you have one for the model, together with `canManage()`.
- **Restricting pages per role.** `canAccessUsing(fn (User $user, string $page): bool => …)` and `canWriteUsing(…)` on the plugin let your app decide who can open each roster, My shifts and Requests & swaps (menu, URL and Livewire calls), and who only looks at them. They work together with `canManage`. A roster page can also override `canWrite()` to be read-only. Without them nothing changes.

### Fixed

- My shifts no longer fails in apps that use `Model::preventLazyLoading()` or `Model::shouldBeStrict()` when someone has asked you to swap a shift or offered one (the roster of each swap is now loaded with the list).

## [1.5.2] - 2026-11-12

### Changed

- Now requires Filament 5.8.3 or later (was 5.0). Older 5.x versions have known security advisories (Composer 2.9 and later refuses to install them), and the plugin cannot be tested on them. The tests now also run on the lowest supported versions before each release.

## [1.5.1] - 2026-11-11

### Fixed

- `useWarpDatePicker(companyDaysOff: true)` now reads the company days off of the roster's tenant (`asTenant()`,
  `RosterEvaluation::tenant()`, the other `tenant()` methods, or `tenantKey()`), not the current panel's tenant. A roster
  read from a staff panel without tenancy, a command or a queued job missed the company days off (the year-end break),
  so the holidays there differed from the manager's screen. Needs Warp DatePicker 1.0.0 or later.

## [1.5.0] - 2026-11-10

### Added

- `useWarpDatePicker()`: the holidays of the roster come from a Warp DatePicker calendar (the panel's or one place's), optionally with company days off. Warp DatePicker is not released yet; nothing changes until you call it.
- A **Marks** legend under the roster explains every mark: rule breaks (red and amber), the dot by a date, a name or "Staff", requests (approved, waiting and "not this shift" side by side), notes, pins, unsaved and changed-since-published cells (and today's clock-in, places, unavailable days and app-set staff needed when the roster uses them).

### Changed

- Shift codes: the "In use" column and toggle is now called **Active**. A code that a roster uses shows a grayed-out **Delete** with the reason in a tooltip, instead of no Delete at all.

### Fixed

- The totals' short headings (Days, Off, Hrs, OT, Hol., Night, Wknd and the code counts) spell themselves out when you point at them: "Wknd" says "Weekend days worked: Saturdays, Sundays and holidays with a work shift".
- On a narrow screen the day columns are cut off at the right edge with nothing to say they scroll. A shadow at the right edge now shows more days to the right, and one next to the names shows days hidden to the left.
- When the roster is taller than the window, the staff needed rows at the bottom looked like they covered the last staff row. A shadow above them now shows the rows continue underneath while there is more to scroll.
- My shifts: on a Sunday, today's number was red on the green circle. It is white now.
- The roster no longer jumps up and down while you work. The status bar above it used to grow to two lines and shrink back as the save status ("Not saved yet", "Saving…", "All changes saved") and short messages changed length, so a click right after typing could land on the next person's row. The status bar now keeps one height: the status, rule count, labour cost and clock-in notice stay on one line (cut with "…" when there is no room, full text on hover and for screen readers), and messages appear on a line below that is always kept free. On a phone the labour cost and the clock-in notice get lines of their own.

## [1.4.0] - 2026-11-07

### Added

- Rule code keys are checked. When a rule, `codes([...])` or `rotations()` names a shift code key that no code has, the rule used to check nothing without a word. Now, each time a roster is read (the page, `RosterEvaluation`, auto-fill), against the current tenant's codes: a key that is another code's label (`AfterShift::make('N')` for the code with the key `night`) throws an `InvalidArgumentException` outside production that names the key, the rules that use it and the right key; a key that matches no code (a typo, or a code this tenant has not created yet) is logged as a warning, once per request. In production both are only logged. `Roster::strictCodes()` makes every unknown key throw (also in production), `strictCodes(false)` only logs. Nothing is checked before any code exists. See "Keys that no code has" in the README.

### Changed

- README, Boost guideline and skill: an example where the code typed in the cells and its key differ (`N` and `night`), and that rules take the key. `staffForUser()` is in the guideline and in the skill's setup steps: when the staff model is not `User`, My shifts otherwise takes the `User` as the staff record and shows an empty calendar.

## [1.3.0] - 2026-11-06

### Added

- `RosterEvaluation::forDay($date)` and `forTeam()`: the rule breaks of a day (`RequiredSkill`) and of the whole roster (`AverageNightHours`, `TeamMaxHours`, budget), with the same keys as a person's `violations` plus `scope`, so tests and dashboards can check them from PHP.
- A JavaScript API for browser tests on the roster's Alpine component (`.fi-warp-sft-roster`): `cellPoint({ staff, date })` (where to click a cell, scrolled into view), `shiftsOnScreen(filter)` (the cells with a code as drawn: code, label, times, rule-break mark, position) and `whenIdle()` (waits until saved and drawn). See "Browser tests (JavaScript)" in the README.

### Fixed

- Rule messages say one in the singular: "1 day of leave", "1 day off", "N 1 time", "for 1 person" (was "1 days", "1 times", "1 people"), in every language with plurals (French also for 0). "Together" now reads "Partners on the same N: 0 (needs 1)" instead of "Needs 2 partner …".
- `RosterEvaluation` with clock-ins: a past scheduled day without a clock-in no longer makes the person's row count as unfinished, so `MinLeaveDays` (also with `yearFrom()`), `MinDaysOff`, `MinHours` and `MinCount` still warn. The day counts as filled in, and as a day off for `MinDaysOff`.

## [1.2.0] - 2026-11-06

### Added

- `JapaneseHolidays::for($year)`: the Japanese holidays of a year as a list of dates.

### Changed

- README: a "Testing" section: a feature test of a rule with `RosterPlan` and `RosterEvaluation`, and what cannot be
  tested from PHP yet. `RosterEvaluation` returns the breaks of each person only; `RequiredSkill`, staff needed,
  `AverageNightHours`, `TeamMaxHours` and the budget mark a day or the roster and are not in it. The section shows how
  to check their setup (`getRosterPayload()`) and their result in a browser test (the list under the bar above the
  roster).

### Fixed

- The shift inbox named today's date for a rule break of the whole roster (a strict budget, a team-wide rule) that
  approving a swap would add. It now says "Whole team".

## [1.1.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-shift-development` skill for building
  rosters and testing them. Select `qalainau/filament-warp-shift` in `php artisan boost:install`, or add it to
  `"packages"` in `boost.json`. See [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).

- `php artisan warp:assign-tenant "App\Models\Team" 1` (with `--dry-run`, and `custom` for a `tenantKey()` key): for apps that add tenancy later, gives the codes, rosters, staff needed, open shifts, availability and clock-ins saved without a tenant to one tenant, so the tenant panel shows them. Cells, requests and swaps move with their roster. Every row without a tenant moves, in one transaction; if the tenant already has a code key or a roster period that would clash, nothing changes and the command fails.
- README: **Adding tenancy to an app that already has rosters** and **Testing with tenancy** (opening a tenant in a test, and what another team's IDs do: they are treated as not found, not as an error).
- `MinLeaveDays::yearFrom(fn (Employee $staff, CarbonImmutable $periodStart) => ...)`: a leave year per person, for leave that has to be taken within a year of the day it was granted. Return the first day of the year this period falls in, or `null` to leave the person out. A year runs for one year from that day (29 February to 28 February). A year that starts during the period counts leave from that day; a year that ends during the period is checked on its last day for the full number of days, and leave after it does not count. Replaces `year()` when both are given. `takenBefore()` and the leave counted from the roster use each person's own start. Marks the row in the roster as before, and in `RosterEvaluation`. README: **A leave year per person**.
- `navigationGroup()` takes a closure (`fn () => __('Shifts & attendance')`), called each time the navigation is built, so the group is translated in the signed-in user's language. A translated string passed while the panel is configured was fixed in the app's default language.

## [1.0.0] - 2026-11-04

### Added

- First release: monthly shift rosters for Filament 5.
- `ShiftRoster` page on a `<canvas>`: type codes or labels (IME too), code list, copy and paste with Excel, fill handle with repeating patterns, undo and redo, pinned cells, groups, phone layout, dark mode. Saved by itself, with per-cell conflict detection. `codes()` limits a roster to its own shift codes.
- Staff needed per shift for every day, weekdays, holidays or a single date, shown as staffed/needed under each day. Staff needed per time of day ("3 people from 11:00 to 14:00"), for anyone working or one shift, counted at every slot of the window (`slotMinutes()`); auto-fill fills windows with the shift codes that cover them. Staff needed from your app: `requirements(fn (CarbonImmutable $date, string $scope) => [...])` per shift, place or time of day, stronger than the numbers on the roster and not editable there.
- Rules checked as you type and on the server with the same results: `MaxConsecutiveDays`, `AfterShift`, `MinRestHours`, `MaxHours`, `MinHours`, `MaxCount`, `MinCount`, `MinDaysOff`, `RequiredSkill`, and requests. Errors or warnings, values per person, limited to some staff.
- Auto-fill that keeps pinned cells and day-off requests, carries the previous period's nights over, spreads nights and weekends, tops people up to their hours and reports what is short.
- Requests from staff with a deadline; publishing with versions and notifications only for people whose shifts changed; closing a roster. Requests have an "I'm done with my requests" button in My shifts, the people who responded in Collect requests, More → Remind about requests, and automatic reminders before the deadline (`remindBefore()`, the `warp-shift:remind` command).
- My shifts for staff, swaps and cover (a night moves with its rest day; nobody can take a shift that breaks their own rules), Requests & swaps for managers with the rule breaks an approval would add, an iCalendar feed. `myShifts(fn ($staff, $tenant) => bool)` shows My shifts per tenant and per person (navigation and access); `$tenant` is the Filament tenant, or what `tenantKey()` returns in a panel without tenancy.
- Open shifts (`openShifts()`): More → Post open shifts lists every short shift from today on (per shift, place and time of day) and posts them, auto-fill's notification offers the same, and a Staff needed number posts one shift for one day (also when it is not short). Only staff who are free that day, not helping elsewhere and would break none of their error rules (availability and who works together included) see them in My shifts and tap "I can work it"; a night brings its rest days along. Managers choose in Requests & swaps (with the reason when someone can no longer take it); choosing puts the cell into the roster and publishes a new version with only that change, closes the open shift when enough people are chosen and notifies everyone. `openShifts(firstCome: true)` gives it to the first person. Stored in `warp_shift_open_shifts` and `warp_shift_open_shift_claims` with the tenant columns.
- Get a new address for the calendar feed in My shifts: the old address stops working at once (new table `warp_shift_calendar_feeds`). The feed of a deleted person stops too.
- Days off and leave in the calendar feed as all-day free events: per roster with `calendarDaysOff()`, or per person with "Show days off and leave too" in My shifts (`off=1` / `off=0` in the address).
- Excel and CSV download and a printable A3 view. 10 languages.
- Notes on a cell (right-click → Note…, Shift + F2): saved and undone with the cell, published, shown in My shifts and the calendar feed, moved by swaps and cover, listed in Excel, CSV and print, and returned by the API.
- `MaxOvertime` rule for Japan's 36 agreement: overtime over 8 hours a day and 40 hours a week (week start of your choice), monthly and yearly limits, the special clause (720 hours a year, 6 months over 45 hours), the law's limits of under 100 hours a month and an 80-hour 2–6 month average (checked with or without the special clause), holiday work on the statutory day off counted apart through `legalHoliday()` (a weekday, or the last day of a week without a day off), earlier months (with their holiday work) from your attendance records through `priorOvertime()`, OT and holiday work totals per person; auto-fill keeps to it as an error.
- Japanese public holidays (`JapaneseHolidays::between()`) from the Cabinet Office list, with the years after it worked out from the holiday law.
- PHP API: `PublishedShifts` reads the latest published version (with approved swaps) for clock-in, attendance or payroll, with times resolved to dates (nights end the next day); `RosterPlan` makes, replaces, merges and publishes rosters from code (optionally without notifications and at a given time); `WarpShift::get()->asTenant()` runs code for one tenant outside a panel, and `currentTenant()` gives that tenant (or Filament's) to your `staffQuery()`. Shift codes have a `meta` column for your own data, returned with each published shift.
- Times typed into a cell (`10-15`, `9:30-14`, full-width too) for hourly shifts: kept with the cell, saved, undone, published, moved by swaps, and used for hours, rest, overtime, cost, My shifts, the calendar feed, the API and the exports. `timeCode()` for empty cells, `breaks()` for the break by length.
- The day by hour: a timeline of one day with drag to move and resize shifts, drag across an empty row to add one, and a chart of the people working at each time against the staff needed.
- Places on a shift (`places()`): sites, posts or counters read from your own model, so a security or cleaning roster needs a few shift codes instead of one per site and time. Right-click → Place… or Shift + F3 puts a place on the selected working shifts; the cell shows a stripe in the place's color and its short label. Saved, undone, copied (`D@TA`), pasted and filled with the cell, kept when the shift changes, removed on a day off. Staff needed per place (also per time of day), each with its own row; auto-fill fills them with that place, and swaps during auto-fill and help from another roster keep places with shifts. Published and announced like a shift change, shown in My shifts, the calendar feed's location, Excel, CSV, print and the import; moved by approved swaps and cover; `PublishedShift::$place` and `$placeName`; `RosterPlan` takes `'place'`.
- Split shifts: two times in one cell (`10-14,17-21`), still one shift code per day. Hours, overtime, payroll, the break (from both times together, the gap is not a break), staff needed by time of day, night premium and labour cost count both times without the gap; rest between shifts runs from the end of the second. The day by hour shows two bars that can be dragged one by one; My shifts and the export show both times, the calendar feed makes two events, the import reads them; `PublishedShift::parts()`, `isSplit()`, `$secondStartsAt`; `RosterPlan` takes `'times' => '10-14,17-21'`.
- Availability (`availability()`): the days and hours each person can work every week ("Tuesdays and Thursdays only", "until 15:00 on weekdays", "Mondays from 17:00", holidays), with changes from a date. Staff register it in My shifts (phone width) and managers change it with right-click → Availability… in the roster (`warp_shift_availabilities`), or the app passes it with `availability(fn ($staff) => […])` and the plugin keeps nothing and shows no form. Checked by the `Availability` rule (added as an error when not listed; `Availability::make()->warn()` for a warning) in PHP and in the browser alike, against the cell's typed times or the code's times. The roster shades days someone cannot work and shows the hours before anything is typed, with the reason in the tooltip and the week in the name's tooltip. Auto-fill puts nobody outside it (and avoids it when it is a warning), help from another roster does not offer them, "Why this person?" names it.
- Whole-team rules: `AverageNightHours` (Japan's average night hours of a ward, with the night band, the hours that count a person, and hours per code) and `TeamMaxHours`, marked on the Staff heading and listed as "Whole team"; a Night total per person.
- Help from another roster (`borrowing()`): borrow someone for a short day, offered in the order spare, free, day off and only when it breaks none of their rules; their home cell is cleared, they show under "Help from other wards", the day is striped and locked in their own ward, and one person can be on one roster of a page per day.
- Fairness over the year (`fairnessYear()`): earlier periods of all wards counted against each person's fair share, a Fairness table, and auto-fill that evens out the year.
- Labour cost from `hourlyWage()`, `allowances()` and `nightPremium()`, per day under the roster and in total above it (`currency()`), and a budget per period (`budget()` and More → Budget) as a whole-team warning or error; auto-fill does not add fill shifts past it.
- Three or four drafts to compare in auto-fill (balanced, requests first, fairness first, lowest labour cost) with their rule breaks, shortages, requests kept, spread and cost.
- "Why this person?" on a shift: the reasons and why each colleague is not on it.
- Import a roster from Excel or CSV, read in the browser, checked in a dialog (people and days found, names and codes not found, only empty cells or replace) and put in like typing.
- Payroll summary per person (days, hours, night hours, weekend and holiday days, overtime, holiday work, counts per shift, allowances, cost) across wards, from the published version, as Excel, CSV or `PayrollSummary` in PHP.
- Clock-ins next to the plan (`actuals()`): passed from your own attendance table (one person at a time, or everyone at once with `batch: true`), with several clock-ins a day, night shifts on the day they started, open clock-ins and the minutes your app counted (worked, overtime, holiday, night); or, without a table of your own, imported from a time clock's CSV or Excel file (More → Import clock-in times: staff number or name, date, clock-in, clock-out, break; checked in a dialog, undone right after) into `warp_shift_actuals`. The Actuals switch shows the plan and the clock-in in each cell, colours late, early, overtime, no clock-in, missing clock-out and work without a shift (`actualsTolerance()`), adds an Actual column to the totals and clock-in bars to the day by hour; today's late and missing people show above the roster. Compared the same way in PHP and the browser. `PayrollSummary::actuals()` and More → Payroll summary from clock-ins give hours, night hours, overtime and cost from the hours actually worked.
- `RosterEvaluation`: the roster's rule breaks and the hours, overtime and holiday work per person from your code, for any range of days and across wards, with settled days from clock-ins and the rest from the published roster (or the draft) — a projection of this month's 36 agreement figures (`overtime()`, `nearLimits()`), plus each day's late and missing clock-ins (`attendance`).
- Who works together: `NotTogether` (at most one newcomer per night, or two people who never share a shift) and `Together` (a preceptor on every newcomer's night), by key, skill or `only()`, per shift code and optionally per place; checked in PHP and in the browser alike, kept by auto-fill (errors never broken, warnings avoided), named in "Why this person?".
- Rotations: `rotations()` and `staffRotation()` (a pattern per person, counted from a start day or carried on from the end of the previous period); More → Apply a rotation (or right-click the rows) fills the rows you pick, leaving pinned cells, day-off requests and days someone cannot work, as one undo step; auto-fill can put rotations in first.
- Leave balance: `leaveBalance()` with the `LeaveBalance` rule; leave requests in My shifts name a leave code and are refused past the balance; auto-fill keeps to it. `MinLeaveDays` warns about people behind on the leave they should take over the year.
- Filament tenancy: codes, rosters, staff needed and everything on a roster are kept per tenant; the staff are limited to the current tenant through a relationship on the staff model (`staffTenantRelationship()`); IDs from another tenant are treated as not found; plugin settings (`canManage()`, `staffForUser()`, `managers()`, `tenantKey()`) apply per panel, so a panel with tenancy and one without can live in the same app. The tenant is stored as `tenant_type` and `tenant_id`, so panels with different tenant models (`Team` and `Company`) never mix rows with the same ID; a code key is unique per tenant in the database too. A tenant panel shows nothing before its tenant is known.
