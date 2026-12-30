# Changelog

## easyCRM Lite 3.0.6 — December 2026

### New
- **Campaigns** is a new field on every person: tick what you sent them, each with its day. The list is yours, in **Settings → Lists → Campaigns**.
- **Many people at once**: select them and press **Add campaign** or **Remove campaign**. When you email many people, choose the campaign in the same window.
- **Filters**: who has, or has not, been sent a campaign, and when the last one was sent.
- **Import and export**: Campaigns has a column of its own. An import adds campaigns and never takes one away.
- **Google Chat**: a button on the page of people with a Gmail address. It copies the address and opens Google Chat in your browser, then easyCRM asks whether you sent the message, and logs it without its text. For anybody else, **Message on Google Chat** is in the … menu.

### Changed
- **The history** has a clearer line between one entry and the next.
- **The User's Guide** covers all this, and explains company names that are also common expressions.

### Good to know
- easyCRM Lite still sends nothing online: it recognises Gmail addresses only, because to recognise a company that uses Google it would have to ask the internet.
- Your data is updated the first time you open this version. A copy as it was is kept in the folder `backups`.

## easyCRM Lite 3.0.5 — December 2026

**easyCRM Lite is now an app, for Windows and Mac.** It is the same program as easyCRMLite pg, in a window of its own.

### New
- **Nothing else to install.** Node.js is no longer needed, and there is no Terminal or black window to keep open.
- **It opens like any other program**: from Applications on a Mac, from the Start menu or the Desktop on Windows.
- **Your data comes with you.** easyCRM Lite opens the data of 3.0.4 where it is, and finds and copies that of 3.0.0 to 3.0.3 the first time.
- **A copy of your data is made** before a new version opens it for the first time, in the folder `backups`.
- **Nothing goes online by itself.** Links you click open in your browser or in your mail program.
- **The User's Guide** describes the app.

### Good to know
- easyCRM Lite is not registered with Apple and Microsoft yet: the first opening needs an approval, explained in the README.
- On Linux, 3.0.4 remains the version to use.


## easyCRMLite pg 3.0.4 — December 2026

**The last version as a ZIP.** From 3.0.5, easyCRM Lite is an app for Windows and Mac.

### New
- **START-HERE**: one file to double-click, wherever you extracted the ZIP. It installs easyCRMLite pg the first time, updates it when the version is newer, and starts it. There is no question to answer in the window.
- **One permanent place**, the folder `easyCRMLite` in your home folder. An update replaces the program and leaves your data where it is: there is no `data` folder to copy any more. The first time, it finds the data of 3.0.0 to 3.0.3 and copies it there.
- **An icon on the Desktop**, `easyCRM`, that stays the same after an update.
- **A page called Start here** at the first opening: why there is a Terminal window and why it stays open, how to open easyCRMLite pg every day, what to do first, and the User's Guide to read or save. Hide it when you like; it stays in **Settings → Guide**.
- **The browser says when easyCRMLite pg is closed**, and goes on by itself when you open it again.
- **A company has its own notes and documents**, and a postal address beside its location.
- **Make it a company**, in the … menu of a contact, for a contact that is really a company: its notes, history and documents move with it. Undo is offered right after.
- **Companies to review remembers your answers**: “Not a match” is kept until the role of the person changes. A company whose name is also a common phrase can be marked, and what it finds goes in a list apart.

### Changed
- **Type is now Lead or Contact.** Companies kept as cards among your contacts are listed in **Settings → Companies to review**, where you convert them. Nothing is converted until you say so.
- The window explains itself in plain words, and the browser opens when the program is ready.
- `install.sh`, `install.bat` and the `start-easyCRMLite-pg` files are replaced by START-HERE.
- A new colour, and a new picture on the Desktop and in the browser tab.

### Corrected
- After a power cut, easyCRMLite pg could say it was already open when it was not.

### Updating from 3.0.0, 3.0.1, 3.0.2 or 3.0.3
Make a backup, close easyCRMLite pg and open START-HERE: it finds your data and copies it to its new place. Your old folder is not changed.

## easyCRMLite pg 3.0.3 — December 2026

### New
- **A User's Guide**, `Users Guide.pdf`, in the easyCRMLite pg folder: what you can do, page by page of your day, and what to do when something surprises you. It is brought up to date with every release.
- **Tasks can have a time**, on the 24-hour clock, and say how long they last. The time can be given once there is a date.
- **The task of a deal is with one person or with everybody on the deal.** The critical tasks of a stage start with everybody, and show on the page of each person.

### Corrected
- Task lines are easier to read in a narrow window.

### Updating from 3.0.0, 3.0.1 or 3.0.2
Unzip 3.0.3 into its own folder and copy your `data` folder across, as described in the README.

## easyCRMLite pg 3.0.2 — December 2026

### New
- **Tasks say which stage they come from**: a task added by a stage of the pipeline shows “Critical task of” and the name of the stage on the Tasks page and on the contact's page too, not only on the deal.
- **The critical tasks of a stage are a proper list**, in Settings → Pipelines: change, remove or add them one at a time. A deal has a link to the tasks of the stage it is in. Changes apply to deals that enter the stage from then on; tasks already on a deal stay as they are.

### Corrected
- **Simpler installation on a Mac**: double-click `start-easyCRMLite-pg.command`, which installs easyCRMLite pg the first time and starts it every time after that. There is nothing to type in Terminal.
- **macOS no longer asks for approval at every start**: the installer takes the "downloaded from the internet" mark off the easyCRMLite pg folder, and only that folder. The first start of a new version may still need **Open Anyway**, in System Settings → Privacy & Security.
- **Settings → About** now says that support is not provided, as the README does.

Nothing changes in your data.

### Updating from 3.0.0 or 3.0.1
Unzip 3.0.2 into its own folder and copy your `data` folder across, as described in the README.

## easyCRMLite pg 3.0.1 — December 2026

### New
- **Restore from a backup**, in Settings → Exports and backup. The backup takes the place of everything, a safety copy of what was there is kept first, and every value is checked; if anything differs, nothing changes. Backups made by 3.0.0, safety copies and the `crm.db` of easyCRMLite 2.10 work too.
- **The backup now holds the imports as well**, with what they left to decide.
- **Your data can move to easyCRM**, the online version: it reads the same backup.

### Corrected
- **A new CRM has something to begin with**, as in 2.10: the pipelines Buyer, Partner and Promoter with their stages, and the values of the lists. In 3.0.0 they were missing, so a deal could not be added before making a pipeline. If you started with 3.0.0, they appear at the next start, only where you have none.
- **Smaller**: parts of the program that easyCRMLite pg does not use were taken out.

### Updating from 3.0.0
Unzip 3.0.1 into its own folder and copy your `data` folder across, as described in the README.

## easyCRMLite pg 3.0.0 — December 2026

**easyCRMLite pg** is easyCRMLite on **PostgreSQL**, packaged inside the program: there is still nothing to install but Node.js, and everything stays on your computer. **easyCRMLite 2.10.0**, on SQLite, remains available, unchanged, for anyone who prefers it.

### New
- **PostgreSQL inside easyCRM.** Your data is now a folder, `data`, next to the program, instead of the file `crm.db`.
- **Your easyCRMLite 2.10 data comes with you.** Put your `crm.db` in the easyCRMLite pg folder before the first start: easyCRMLite pg copies everything into PostgreSQL, checks every value, and tells you how many people, companies and deals it brought over. `crm.db` is not changed, and a copy of it is saved in `backups/` first. If anything differs, nothing is kept and easyCRMLite pg says why.
- **A page for every contact, company and deal**, with its own address: the browser's Back button returns to the list as it was. Fields are changed by clicking them, one at a time, with Undo.
- **Deals first.** easyCRMLite pg opens on Deals; the boxes at the top are Deals, Contacts, Leads, Companies, Tasks, Follow up, Archived.
- **Companies have their own email, phone, website and location**, and a company's page lists its contacts, leads, archived people and deals.
- **Settings** in one place: Lists, Pipelines, Companies to review, Imports, Exports and backup, About.
- **Place names in their own language**: Milano, not Milan; Lefkosia and Lemesos in Cyprus.

### Kept from easyCRMLite 2.10
- Exports and backups are saved on the **Desktop or in Downloads**, as you choose, with **Show in Finder** (Explorer on Windows).
- Files on your computer attached to contacts in easyCRMLite 2.10 still open with their usual app.
- The same installers and start files for Mac, Windows and Linux.

### Good to know
- **One easyCRMLite pg at a time.** A second one on the same data stops with a message instead of starting.
- **Larger**: about 40 MB once installed, and the `data` folder takes about 40 MB even when empty.
- **No way back to easyCRMLite 2.10** for data entered in easyCRMLite pg. Keep your old easyCRMLite folder as long as you like: it is not touched.
- **Back up with 💾 Backup** (in Settings → Exports and backup). To copy the `data` folder by hand, close easyCRMLite pg first.
- New documents are web links (Google Drive, Dropbox…). Files attached in easyCRMLite 2.10 keep working.
- **Restore** from a backup file is not in easyCRMLite pg 3.0.0.
- Email is not read by easyCRMLite pg: the online version, easyCRM, does that.

## easyCRMLite 2.10.0 — December 2026

### New
- **Occupation: the kind of job.** A new field next to Role. Role keeps the job title as written (often a whole LinkedIn headline); Occupation says what kind of job it is, from a list: HR, Legal, Executive / Owner, Finance / Accounting, Consultant / Advisor, Coach / Trainer, Sales / Marketing, Technology, Operations, Academic / Research, Media / Publishing, Other. Use it in 🔍 Filters (Occupation is HR, Occupation is not Legal…), in ✏️ Set field and in the yellow cells; it is shown in the contact window and can be changed in Edit Contact.
- **Filled for you, once.** At the first start of 2.10, people with no Occupation get one guessed from their Role (and, when the Role says nothing, from tags such as HR or Lawyer). People whose Role gives no clue are left empty, for you to set. A copy of the database is saved in `backups/` first.
- **New people get one too.** Added by hand with Occupation left empty, or imported, a person gets the Occupation guessed from the Role. An imported file can also have its own Occupation column.
- **Search results say which group each person is in**: a small letter before the name, L Lead, C Contact, Co Company record, A Archived (only while you search).
- **Interaction column in the people table**, after Name: the value, and under it the day it was set. Click it to change it in place.
- **The Occupation list is yours**, in ⚙️ Controls → 📋 Lists, like Interaction: add, rename, merge, reorder, delete.
- **A new deal window.** The stages are a bar you click, what is still to do comes first, finished tasks fold into one line, and the entry boxes open only from their ＋. Won and Lost are at the top, Delete is under ⋯. One date format throughout. On a narrow screen it becomes one column.
- **Tasks in a deal can be edited and deleted**, not only added, done and reopened.
- **The company of a deal is fixed once set.** A deal without one has ＋ Add company. A mistake is corrected with ✏️ next to the deal's name, after a confirmation. The company is no longer in ✏️ Set field for deals.
- **The 🔔 bell works on leads.** It shows when you click it, and those leads count in Need Follow-up. Leads are never flagged by the 30-day rule, and the bell does not change their last contact date. Logging an interaction clears it.
- **About, at the bottom of ⚙️ Controls**: the version you are running and its date, the product owner, the publisher, the licence, and where to get support or report a problem.
- **Saving an edited contact closes it.** After Edit, saving goes back to the list instead of reopening the contact's window.

### Fixed
- **Adding or removing a tag saves only the tags.** Before, it saved the whole record as the page remembered it, so a page left open could overwrite newer data.
- **🏷️ Add did nothing, with no message,** for a person added after the page was loaded.

### Notes
- Exports (all contacts, an import batch, a filter) have an Occupation column after Role.

## easyCRMLite 2.9.0 — December 2026

### New
- **📋 Lists, in ⚙️ Controls.** One window for the lists behind your fields: Interaction, Source, Location, Deal roles and Tags. For each value it shows how many records use it (click the number to see them in the main list). Add a value; click one to rename it, or rename it to another value to merge the two; ▲▼ to change the order; 🗑️ to delete it, choosing where its records go (another value, or empty). Renames, merges and deletions also change the saved filters that use the value. A copy of the database is saved in `backups/` before each rename, merge or delete.
- **Interaction is now your list.** The Interaction dropdowns (Add, Edit, the yellow cells, ✏️ Set field, filters) show the values of 📋 Lists, in their order. Source, Location and Deal roles stay free to type: the list feeds the suggestions, and new values typed on a record appear in it.
- **Notes in one box.** In the contact window and the deal window, notes sit in a single box, newest first, each with its date and time. Hover a note for ✏️ (edit in place) and 🗑️; type in the box below and press 💾 Add or Ctrl/⌘ + Enter. Long histories scroll inside the box. 📌 Note jumps to it.
- **Deals have dated notes too**, like people. A deal's old notes text becomes its first note, dated when the deal was created.
- **📤 Export CSV of a filter.** In the yellow filter line, for People, Companies and Deals: the records the filter shows, or only the ticked ones. The filter's own fields come first; people get their latest note. The file is named after the filter and the date, opens in Excel and Numbers, and imports back into easyCRM.
- **You choose where exports and backups go.** 📤 Export CSV (a filter's, or all contacts), the export of an import and 💾 Backup now ask "Save to: Desktop or Downloads", save the file there themselves and say its name, with 📂 Show in Finder. Before, the browser saved them silently, often with no sign of where. Files are named after what they hold and the date: `Meeting TO DO 2026-12-14.csv`, `All contacts 2026-12-14.csv`, `easyCRM backup 2026-12-14 1111.json`.

### Fixed
- **Import of notes over several lines.** A CSV cell in quotes can now hold line breaks (a message copied with its paragraphs): it stays one cell, and the note keeps its lines. Before, each line was read as a new row. A doubled quote ("") inside a quoted cell is now read as one quote.

### Notes
- Backups include the lists and the deals' notes.
- Deleting a deal deletes its own notes; notes of people stay with them.

## easyCRMLite 2.8.0 — December 2026

### New
- **🔍 Filters.** Build a filter once, give it a name, and it appears next to your groups at the top. Opening it selects the records again, so its list is always current.
- **A filter lists People, Companies or Deals**, and can look at every field: Type, Interaction and its date, location, source, tags, company, notes, last contact, logged interactions, open tasks and deals for people; tags, Contacts, leads, archived people and deals for companies; pipeline, stage, status, days in stage and "over its timeframe" for deals.
- **Lines, each with its own "and" or "or".** Inside a line, choose whether all its conditions must match or any of them; each line then narrows what the line before left. Example: line 1, Type is Lead and Interaction is empty and Location contains Nicosia; line 2, Email is not empty or Phone is not empty.
- **Each field offers the conditions that fit it**: lists show their values to pick from; text can contain, not contain, be or not be a value, or be empty; numbers can be "has some" or "has none" (companies with or without Contacts or deals) or compare with a value; dates can be before, after, or in the last N days.
- **A count after each line** shows at once which line empties the result, and the total before you act.
- A People filter shows its people in the main list, where the bulk actions (email, tag, type, archive) work on them as usual. A Companies filter shows its companies in the main list the same way, ready to merge, tag or delete; a Deals filter shows its deals there too, ready to close as won or lost, or delete.

### Changed
- **💼 Deals is a box at the top, and the board opens in the main window.** The boxes now read All Contacts · Companies · Deals · Leads · Tasks · Follow-up. The Deals box counts the open deals; clicking it shows the pipeline board where the contacts are listed: the pipelines as tabs, Open / Won / Lost, and ➕ New deal. **Drag a card to another column** to move the deal to that stage (its critical tasks are added as usual); click a card to open the deal. The 🗂️ Board / 📋 List buttons switch to a plain list of the deals, where you can select several and close them as won or lost, or delete them. The 💼 Deals button and the Deals pop-up are gone.
- **🧭 Pipelines moved to ⚙️ Controls**: create, rename and delete pipelines, and add, order and set up their stages there.
- **A filter shows the fields it uses.** Each field the filter looks at gets its own column in the table (Interaction, Location, Open tasks, Leads, Days in stage…) and its own line on each card in the grid, for People, Companies and Deals.
- **Change a field without opening the record.** In a People filter, click a yellow cell (or a yellow line on a card) and it becomes a list, a text box or a date to change in place: Enter or a choice saves, Esc cancels. Counts (open tasks, deals, logged interactions) are not editable. In the deals list, click the Stage or the Company to change it.
- **✏️ Set field, in bulk.** In the bulk bar for people and for deals: pick a field (the filter's fields come first) and a value, confirm, and it is set for all the selected records. Deals: Stage (closed deals and pipelines without that stage are left as they are), Status (open, won, lost) and Company.
- **💼 Create deal, from a selection.** In the bulk bar for people and for companies: pick the pipeline and one deal is created for each selected record. A person's deal has that person and their company (if they have one); a company's deal has the company. The title is the company's name, or the person's name when there is no company. With one record, the new deal opens.
- **💼 for people with an open deal**: in its own column of the table (after the selection box) and on the cards. Hover to see the deal; click to open it (or the person, when there are several).
- **A changed Interaction gets the date and time of the change.**
- A changed record stays in the list, marked green, until the filter is run again.
- **Tab to the next record.** In the contact, company and deal windows, Tab opens the next record of the list (or of the board, column by column) and Shift+Tab the one before; ◀ ▶ and "3 of 12" next to the name do the same. Typing in a field is not affected.
- **📦 Archived is now a ready-made filter** in the 🔍 Filters bar, with its count, instead of a box at the top.
- **Companies are listed like contacts.** The 🏢 Companies card at the top shows them in the main list, in the table or the grid, with the number of Contacts and open deals of each (leads and archived people are not counted there, but a Companies filter can look at them, so "no Contacts, no leads, no archived people" finds the truly empty ones). Search them, tag them, and select several to merge, tag or delete. Click a company to open it: its tags, its own record, its Contacts, its deals (with ➕ New deal), and Rename, Merge into… and Delete. This replaces the Companies window of 2.6.
- **Status is now Type, with a third value: Company.** Some records are an organisation's own entry, not a person (an info@ address, a company page). Mark them Company and they join their company (or a company with their name) as its own record, marked 🏢 in the companies list, and leave Leads, All Contacts and follow-up. Set it in the contact window, or for many at once with 🎯 Type.
- Backups now include your filters.
### Fixed
- In Edit Contact and Add Contact, the Interaction list was squeezed to a sliver by the date box next to it.

## easyCRMLite 2.7.0 — December 2026

### New
- **💼 Deals.** A deal is one opportunity: it links one or more people and, if you want, one company, and holds everything about the negotiation: its stage, history, tasks, documents and notes. The people on a deal are interchangeable: when someone leaves, take them off the deal and add their successor; nothing has to be moved, because the history belongs to the deal.
- **People on a deal have roles** (decision maker, day-to-day contact, or any role you type) and dates: who joined and when, who was taken off and when. Every logged interaction says who it was with.
- **Pipelines**, one per kind of business: Buyer, Partner and Promoter to start with, and any you add. Each stage has a timeframe in days and its critical tasks, which are added to the deal when it enters the stage. A deal past its stage's timeframe is marked ⏰: a nudge, nothing is blocked. Stage names, timeframes and tasks are yours to change in ⚙️ Pipelines.
- **The deals board** shows a pipeline's open deals by stage, and the won and lost ones apart. A deal with nobody on it says so, and stays open.
- **Won, lost, and what comes next.** Closing a deal leaves its people where they are: the relationship goes on. When the relationship changes (a promoter becomes a buyer), close the deal and start a new one from it in the other pipeline; the new deal remembers where it came from.
- The contact window lists the person's deals, with a 💼 Deal button to start one; the Companies window shows each company's open deals.

### Changed
- **Deleting a person keeps their part of a deal's history**: what was logged with them on a deal stays on the deal, marked as a removed contact. Their personal notes and interactions outside deals are deleted as before.
- Backups now include deals and pipelines. Restoring an older backup keeps your current pipelines.

## easyCRMLite 2.6.0 — December 2026

### New
- **🏢 Companies window**: every company with its active people, leads and archived people. Rename a company (its people follow), merge duplicates (their people move to the one you keep), or delete one (its people stay, without a company). Filter to companies with nobody, or with archived people only, to clean the list.
- **Company suggestions while typing**: the Company field suggests the companies you already have, including near-misses ("Wylap" suggests Wylab). A new company is created only when you choose it; a web address typed as a company ("www.example.com") is offered as the name "Example", with the address moved to Website.
- **Imports flag look-alike companies**: a new company in a file that looks like one you already have is listed under To decide, to merge or keep.
- **Status: Lead or Contact**, set by you. A Lead is someone who has not answered yet; a Contact is someone the conversation has started with. People you add by hand start as Contacts, imported people as Leads. Change it in the contact window, or for many at once with 🎯 Status.

### Changed
- **Leads are no longer worked out automatically.** The old rule (no email and no logged call or message) put people in the wrong place: an email address says nothing about whether someone answered, and a bulk email would empty the list. The first start of 2.6 sets each person's Status from where they are today; people whose Interaction shows they replied, and archived people, become Contacts.
- **Interaction is a list**: Not contacted, Invited, Connected, Accepted, Outreach (with or without reply), Light reply, Inbound pitch, Network possible, Call to book, Call booked, To meet, Met, In conversation, Later, with an optional date beside it. Existing values are converted on the first start ("Invited 9 Dec - pending" becomes "Invited, pending" with the date); any words that do not fit the list are kept in the contact's notes.
- **Location is one field**, written "City, Country". City and country are merged into it on the first start. The place filter offers each city and country found in it.
- A copy of your database is saved in the `backups` folder before the first start converts anything.

## easyCRMLite 2.5.0 — December 2026

### Changed
- **easyCRM now uses the database built into Node.js** instead of the separate `sqlite3` component. Recent versions of npm (12 and later) no longer run the setup step that component needed, so a new install could finish without errors and then fail to start. Now the installer downloads only one small component and nothing has to be built on your computer.
- **Needs Node.js 22.13 or newer** (the current LTS is fine). The installers check it, and easyCRM says so clearly if it is started with an older version.
- Your `crm.db` opens as it is: same file, nothing to convert.

### Fixed
- Two database queries written in a way the new database does not accept (the count of pending tasks, and Last contact when you log an interaction) were corrected.

## easyCRMLite 2.4.1 — December 2026

### New
- **Role field** (e.g. "Head of HR", "CEO") in the contact form. It is shown in small grey text under the name in the table and on cards, and in the contact window. Search finds it, CSV export includes it, and CSV import reads a "Role" (or "Job title", "Title", "Position") column.
- **More fields on each contact**: personal email (a second mailbox), city, country, source (how you got in touch: LinkedIn, Event, Referral… — an open list, type a new one to add it), LinkedIn profile, and Interaction (where the conversation stands, in your own words).
- **Filters by country, city and source** above the list, next to the tag filter.
- **⚙️ Controls**: Import, Export, Backup and Restore now sit together in one window, with the list of your imports.
- **Every import is a batch** with its own date and file name. In Controls you can show the contacts an import created or updated, or delete the contacts it created (a safety copy of the database is saved first; contacts it only updated stay).
- **Imports no longer overwrite your data.** An import fills empty fields only. Where a field already holds a different value, or a contact matches on the name only, it is listed under **To decide**: keep or replace, field by field or all at once, or "not the same person, create new". Notes and tags from the file are added.
- **Columns easyCRM does not know are kept**, as "Other data" on the contact, and listed in the import result; nothing is dropped silently. LinkedIn exports are read too: profile address, headline as role, search terms as tags.
- **Leads** view: contacts nobody has been in touch with yet (no email and no logged call, email, meeting or LinkedIn message) are kept apart from the main list. A switch on each contact puts it in Leads or in the main list by hand. Archived contacts stay in Archive.
- **The contact window shows every field**, in groups, with "—" where a field is empty, so a missing value is visible.
- **Search looks everywhere**: in every group (contacts, leads, archived) and in every field, notes and logged interactions included.
- **Manage tags** shows tags that look alike ("ARM research" / "ARMResearch") and tags stored with different capitals, with a button to unify them.
- **Website without https://**: type `hrcigroup.com` and easyCRM saves it as `https://hrcigroup.com`; the browser no longer refuses it with "Enter a URL". The same applies to imported files.

- **Delete a task from the contact window** with 🗑️ next to ✏️. easyCRM asks once before deleting (also in the Tasks view).

### Changed
- **Emails are recorded only under Interactions**, no longer also as a completed "📧 Email: …" task. The first time 2.4.1 starts, it removes those email tasks created by 2.4.0, after saving a copy of the database in the `backups` folder. The interactions stay.

### Changed (data safety)
- **Deleting a contact deletes everything linked to it** (tasks, interactions, notes, documents) in one step, all or nothing. Records left behind by contacts deleted with older versions are removed once at start, after a safety copy in the `backups` folder.

### Fixed
- **CSV export now includes the Website** (the column was always empty), and values containing quotes no longer break the file.
- **Adding a task from the list no longer opens another contact's window.** Before, after ✅ on a row easyCRM reopened the last contact you had looked at (which showed "No tasks"). Now you just see "Task added for <name>". If you add the task from inside a contact's window, that window refreshes and shows it.
- The **Add New Task** window shows who the task is for, and always opens with empty fields.
- The same stray window could appear after editing a task in the Tasks view, or after changing tags or editing a contact from the list. Fixed too.

## easyCRMLite 2.4.0 — October 2026

### New
- **Table view: wider Name column**, narrower Company; names stay on one line with the 🔔. Long names, emails or company names are shortened with “…” and shown in full when you hover over them.
- **📧 Bulk email**: select contacts and click **📧 Email** in the bulk bar. easyCRM opens your mail app (Mail, Outlook…) with your own address in To and the selected contacts in **BCC**; you write and send as usual. Contacts without an email are skipped (and listed), duplicates are sent once, and more than 50 recipients are split into several emails. Afterwards easyCRM asks “Did you send it?” — if yes, it logs an “email” interaction and a **completed task** (“📧 Email: subject”) on each contact and sets Last contact to today.
- **Single emails are recorded too**: click a contact's email address — your mail app opens, and easyCRM offers to record it the same way (interaction + completed task + Last contact today).
- **Tag window**: click a contact's tags (in the table, on a card, the 🏷️ button or “Add” in the contact window) to open a small window: remove a tag with ×, add one from your existing tags or create a new one by typing, and 🔍 to show all contacts with that tag. Changes are saved at once.
- **Easier selection in the Table view**: click anywhere in the left strip of a row to tick it (no need to hit the small box). Press and slide up or down to tick many at once (starting on a ticked row unticks instead); slide to the edge of the list and it scrolls by itself. **Shift+click** ticks everything between the last row you clicked and this one.
- **You can see which group you are browsing**: the box at the top you clicked (All Contacts, Tasks Due, Need Follow-up or Archived) is outlined in blue with a “VIEWING” badge.
- **× in the search box**: appears as soon as you type; one click (or **Esc**) clears the search and shows all contacts again.

## easyCRMLite 2.3.0 — October 2026

### New
- **♻️ Restore** (next to 💾 Backup): choose a backup file and easyCRM shows what is in it compared with your current data. On confirmation it **1)** saves a copy of your current database in the `backups` folder (`crm-before-restore-<date>.db`), then **2)** replaces all data with the backup. If anything goes wrong, nothing is changed.
- **Documents can be files on your computer**, not only web links. In "Add Document" choose **📁 File on this computer**, click **📂 Browse…** (or paste the file's location) and easyCRM remembers where it is. Clicking it opens the file with its usual app (Preview, Word, Excel…); 📂 shows it in Finder / Explorer. The file stays where it is; if it is moved or renamed, easyCRM shows "file not found" and you can point it to the new place with ✏️. On Linux the Browse window needs `zenity`; otherwise paste the location.
- Backups now also include the list of companies.

### Notes
- Version 2.2 was internal only; 2.3 contains everything since 2.1.
- Backups made with 2.1 can be restored with 2.3.

## easyCRMLite 2.1.0 — October 2026

### New
- **Clearer contact cards (Grid view)**: equal-height cards with buttons along the bottom, company under the name, a "Follow up" badge instead of orange names, and "Last contact: 12 days ago" with a green / amber / red dot.
- **Activity on each card**: next open task (red when overdue), last interaction and latest note.
- **Tag picker**: choose tags from a searchable list (with how many contacts use each) instead of typing them into a pop-up; works for single contacts, bulk add / remove, and the Add / Edit forms. Typing a tag that exists with different capitals ("author") reuses the existing one ("Author").
- **Tasks view**: each task on one line; overdue (red), today (blue) and upcoming are clearly different, with "overdue 6 days" / "due in 7 days"; completed tasks sit in a grey, collapsible box as faded, struck-through rows.
- **Multi-tag filter**: tick several tags in the filter panel and choose **any** (at least one) or **all** (every one); searchable, with how many contacts use each tag.
- **Tag filter follows the view**: in the active view it lists only tags used on active contacts, in the archive only tags used on archived contacts, each with its count. If a search finds nothing, easyCRM says how many archived contacts match, without showing them unless you ask.
- **Tag manager** (⚙️ Manage tags…): rename, merge and delete tags across all contacts (archived included); spots the same tag stored with different capitals ("Author"/"author", one-click **unify**) and look-alike tags ("ARM research"/"ARMResearch").
- **Fixed top area**: the title, stat boxes, search bar and buttons stay in place; only the contact list (or task list) scrolls, inside its own box, and in Table view the column titles stay visible at the top of that box.

### Changed
- Requires **Node.js 20 or newer** (LTS recommended). The database component was updated (sqlite3 6), which removes the security warnings npm showed during installation. On Linux this needs a 2024+ system (e.g. Ubuntu 24.04); older Linux should stay on 2.0.

### Fixed
- **"Select all" selected hidden contacts too** (including archived ones and those hidden by a filter), so a bulk action could change contacts you couldn't see. It now selects only the contacts on screen.
- Bulk follow-up used an OK/Cancel pop-up where "Cancel" meant "unmark", so clearing follow-up in bulk was confusing. It now offers clear "Mark for follow-up" / "Clear follow-up" buttons.
- Open tasks without a due date were not shown anywhere in the Tasks view; they now have their own "No due date" group.
- Clicking "Need Follow-up" while a tag filter was set showed the full list, but the next refresh (or switching to Grid) silently re-applied the hidden tag filter. The stat boxes now clear the filters and the list stays consistent.
- The tag filter is no longer case-sensitive and lists each tag once, including tags used only on archived contacts.
- Tags can no longer contain commas (a comma now separates tags in the picker).


## easyCRMLite 2.0.0 — October 2026

### New
- **Companies**: contacts linked to companies; click a company to filter.
- **Archive** contacts instead of deleting them; archived view.
- **Notes thread** per contact (multiple dated notes).
- **Document links** per contact (Google Docs / Drive or any URL).
- **Website** field on contacts.
- **Bulk actions**: archive, follow-up flag, add task, add/remove tags.
- CSV import auto-detects comma or semicolon separators and reads a `Website` column.

### Fixed
- Tags or company names containing an apostrophe (e.g. `O'Brien`) broke buttons; text can no longer be interpreted as code.
- Editing a note or interaction that contained a line break failed.
- Only web and email links are opened from website and document fields.
- Tag filter matched partial words (`lead` matched `leader`).
- Switching views or reloading dropped the active tag/search filter.

### Changed
- easyCRM now listens only on your own computer (127.0.0.1) and no longer accepts requests from other websites.
- New one-click installers and start files for Windows (`install.bat`, `start-easyCRM.bat`) and macOS/Linux (`install.sh`, `start.sh`, `start-easyCRM.command`).
- `npm run reset` works on Windows and asks for confirmation.
- The setup wizard was removed: the database is created automatically on first start.
- Requires Node.js 18 or newer (LTS recommended).

### Upgrading
Copy your existing `crm.db` into the new folder before the first start; it is migrated automatically.
