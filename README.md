# easyCRMLite — Simple, Private, Local CRM

**Open source** (MIT licence) · free to use, personally and commercially

easyCRMLite is a contact manager that runs entirely on your own computer.
No cloud, no account, no subscription: your data stays on your computer, and easyCRMLite opens only there.

> **More than one person, or on your phone too?** That is **[easyCRM](https://github.com/antoniospecchia/easyCRM-online)**, the online version for several users, on your own hosting. [What it adds](#need-it-for-several-people-or-on-your-phone)

## Two local versions

| | **easyCRMLite pg 3.0.3** | **easyCRMLite 2.10.0** |
|---|---|---|
| Database | PostgreSQL, packaged inside the program: no database server to install | SQLite, built into Node.js |
| Status | Current, still being developed | Frozen: no further changes |
| Your data | One folder, `data`, about 40 MB even when empty | One file, `crm.db`, usually a few hundred KB |
| Installed size | About 40 MB | A few MB |
| Screens | A page for each contact, company and deal | Windows above the list |
| Users | One, no login | One, no login |
| Email | Not read by the program | Not read by the program |
| Moving between them | From 2.10: your `crm.db` is copied at the first start, every value checked | To 3.0: yes, as on the left. Back from 3.0: not possible |

**Which one?** easyCRMLite pg is the version that keeps growing. easyCRMLite 2.10 stays available, unchanged, for anyone who prefers the smallest program and a single data file. Both need only Node.js.

Everything below describes **easyCRMLite pg**. easyCRMLite 2.10 comes with its own instructions inside its ZIP (see [easyCRMLite 2.10](#easycrmlite-210-sqlite)).

## What it does

- **Deals and pipelines**: each opportunity links its people (with roles) and one company, and keeps its own history, tasks and documents. Pipelines per kind of business, with stages that have a timeframe and critical tasks; a board where deals move from stage to stage. When a deal enters a stage, the critical tasks of that stage are added to it; you decide what they are in **Settings → Pipelines**, or from the deal, with **Edit the tasks of this stage**. easyCRMLite pg opens on Deals.
- **A page for every contact, company and deal**, with its own address: the browser's Back button returns to the list as it was. Click a field to change it; Undo is offered for a few seconds.
- **Contacts** with role, occupation (from a list), email and personal email, phone, website, company, location, source, LinkedIn, Interaction (where the conversation stands, from a list, with a date) and tags
- **Leads and Contacts**: each person is a Lead (has not answered yet) or a Contact (the conversation has started); Leads have their own view. **Archive** keeps the list clean.
- **Companies** with their own email, phone, website and location; a company's page lists its contacts, leads, archived people and deals. Companies can be merged, tagged and deleted.
- **Tasks** with a date and, if they need one, a time; on a deal, with one person or with everybody. An **interaction log** (calls, emails, meetings), **notes** with date and time, and **documents** as web links (Google Drive, Dropbox…)
- **Follow-up** 🔔: contacts you have not been in touch with for 30 days are flagged
- **Email from easyCRMLite pg**: tick several people and click Email: your mail app opens with them in BCC, and easyCRMLite pg offers to record it
- **Search** across everybody and every field; **Filters** saved on any field of people, companies or deals, built in lines with "and" / "or"
- **Bulk actions**: tag, archive, flag, add tasks, set a field or delete several records at once
- **Settings → Lists**: the values behind Interaction, Occupation, Source, Location, Role in a deal and Tags: add, rename, merge, reorder, delete, with a safety copy before each change
- **Safe imports** (CSV): every import is a batch you can show or undo; it fills empty fields only and lists anything else for you to decide
- **Exports and backup**: CSV of everybody, of an import or of a filter, and a backup of everything, saved on your **Desktop or in Downloads**, with **Show in Finder** (Explorer on Windows). **Restore** puts a backup back
- **Place names in their own language**: Milano, not Milan; Lefkosia and Lemesos in Cyprus

**How to use it, day by day:** see the **User's Guide**, `Users Guide.pdf`, inside the ZIP.

## Download

Get the latest version from the **Releases** page:

👉 **<https://github.com/antoniospecchia/easyCRM/releases/latest>**

Under **Assets**, click **`easyCRMLite-pg-v3.0.3.zip`** (the version number changes with each release).

> Use the ZIP from **Releases**, not the green **Code → Download ZIP** button: the Releases ZIP is the tested program, and on Mac and Linux it keeps the start files ready to run.

To be told when a new version comes out: on the GitHub page click **Watch → Custom → Releases** (needs a free GitHub account).

## Installation

You need **Node.js 22.13 or newer**, the free engine easyCRMLite pg runs on. Install the **LTS** version (the one marked "Recommended") from <https://nodejs.org>. Nothing else: PostgreSQL is inside easyCRMLite pg.

### Windows

1. Install Node.js LTS from <https://nodejs.org>. Keep the default options.
2. Download the ZIP (see [Download](#download) above).
3. Right-click the ZIP → **Extract All…** and choose a folder, e.g. `Documents`.
4. **Coming from easyCRMLite 2.10?** Copy your `crm.db` into the new folder now (see [Coming from easyCRMLite 2.10](#coming-from-easycrmlite-210)).
5. Open the extracted folder and double-click **`install.bat`**.
   If Windows shows "Windows protected your PC", click **More info → Run anyway**.
6. When the installation finishes, answer `y` to start easyCRMLite pg. Your browser opens at <http://localhost:3000>.

**Every day after that:** double-click **`start-easyCRMLite-pg.bat`**. Keep the black window open while you use easyCRMLite pg; close it to stop.

### macOS

1. Install Node.js LTS from <https://nodejs.org>.
2. Download the ZIP (see [Download](#download) above) and double-click it to extract it, e.g. into `Documents`.
3. **Coming from easyCRMLite 2.10?** Copy your `crm.db` into the new folder now (see [Coming from easyCRMLite 2.10](#coming-from-easycrmlite-210)).
4. Open the extracted folder and double-click **`start-easyCRMLite-pg.command`**. The first time, it installs easyCRMLite pg.
5. **If macOS blocks the file**, close the message with **Done** (not "Move to Trash"). Open **System Settings → Privacy & Security**, scroll down to the message about `start-easyCRMLite-pg.command`, click **Open Anyway** and confirm.
6. When the installation finishes, type `y` and press Enter. Your browser opens at <http://localhost:3000>.

**Every day after that:** double-click the same file, **`start-easyCRMLite-pg.command`**. Keep its window open while you use easyCRMLite pg.

**If the double-click does not work**, install from Terminal, with nothing to type: open **Terminal**, drag the file **`install.sh`** (the file, not the folder) onto its window, then press Enter once.

> macOS marks every file downloaded from the internet, and blocks the marked ones it does not know. The installer takes that mark off the easyCRMLite pg folder, and only that folder, so that macOS does not ask again at every start.

### Linux

Any Linux that runs a current Node.js LTS.

```bash
cd easyCRMLite-pg-v3.0.3
./install.sh
./start.sh
```

## Coming from easyCRMLite 2.10

Your contacts come with you, checked value by value.

1. **Close easyCRMLite 2.10.**
2. Copy **`crm.db`** from your old easyCRMLite folder into the new `easyCRMLite-pg-v3.0.3` folder (on a Mac, hold **Option** while dragging, so it is copied, not moved).
3. Install and start easyCRMLite pg as above. At its first start it saves a copy of `crm.db` in `backups/`, copies everything into PostgreSQL, compares every value, and tells you how many people, companies and deals it brought over.

- `crm.db` itself is not changed, and your old folder is not touched: easyCRMLite 2.10 still opens it.
- If any value differs, nothing is kept and easyCRMLite pg says why. To start with no data instead, move `crm.db` out of the folder.
- **There is no way back**: what you enter in easyCRMLite pg cannot be moved to easyCRMLite 2.10.
- Files on your computer that you attached to contacts in 2.10 still open from easyCRMLite pg. New documents are web links.

## Your data

- Everything lives in the **`data`** folder inside the easyCRMLite pg folder.
- **To back up**: **Settings → Exports and backup → Backup of everything → Save**, then choose Desktop or Downloads. To copy the `data` folder by hand instead, **close easyCRMLite pg first**: a copy taken while it runs can be broken.
- **To restore**: **Settings → Exports and backup → Restore from a backup**. The backup takes the place of everything in the CRM; a safety copy of what was there is kept first, and every value is checked. Backups made by 3.0.0 work too.
- **One easyCRMLite pg at a time**: a second one on the same data stops with a message instead of starting.
- easyCRMLite pg only listens on your own computer (`127.0.0.1`); other devices on your network cannot open it.
- Before a merge, a list change, the deletion of an import or a restore, a **safety copy** of all the data is kept (the last 30), in **Settings → Exports and backup**.

### Importing contacts (CSV)

**Settings → Imports.** The first row must hold column names. Recognised columns: `Name`, `Role` (or `Job title`), `Occupation`, `Email`, `Personal email`, `Phone`, `Company`, `Website`, `Location` (or `City` and `Country`), `Source`, `Interaction`, `LinkedIn`, `Notes`, `Tags`. Only `Name` is required. Any other column is kept on the contact as "Other data". Each import is a batch you can find in **Settings → Imports**; it fills empty fields and lists differing values, and new companies that look like existing ones, for you to decide. Imported people start as Leads. Comma- or semicolon-separated files both work.

```
Name,Email,Phone,Company,Website,Notes,Tags
Jane Doe,jane@example.com,+44 20 1234 5678,ACME Ltd,https://acme.example,Met at expo,"client,vip"
```

## Updating to a newer easyCRMLite pg

Unzip the new version into its own folder and copy your `data` folder across. Your old folder stays untouched, so it is also your backup.

**Which version do I have?** When easyCRMLite pg starts, its window shows a line like `Version: 3.0.3`; it is also in **Settings → About**.

1. **Close easyCRMLite pg**: close its window (on a Mac, press **Ctrl+C** in Terminal first).
2. **Download** the new ZIP and extract it into a new folder. Never extract it into your old folder.
3. **Copy your data**: copy the **`data`** folder from the old folder into the new one.
4. **Install**, in the new folder: double-click `install.bat` (Windows) or `start-easyCRMLite-pg.command` (Mac), or run `./install.sh` (Linux). On a Mac, the new version may need **Open Anyway** once, as in the [installation](#macos).
5. **Start** from the new folder, and hard-refresh the browser (**Ctrl+F5** on Windows, **Cmd+Shift+R** on a Mac) so it loads the new screens.
6. Check your contacts are all there. Keep the old folder for a few weeks, then delete it.

## Troubleshooting

| Problem | What to do |
|---|---|
| "Node.js is not installed" | Install Node.js LTS from nodejs.org, then close and reopen the installer. |
| "easyCRMLite pg needs Node.js 22.13 or newer" | Install the current **LTS** version from nodejs.org, then run the installer again. |
| "permission denied" in Terminal (Mac) | The folder was dragged instead of the file. Drag **`install.sh`** onto the Terminal window and press Enter. |
| macOS asks for approval at every start | Versions before 3.0.2 did not take off the download mark. Update to the latest version. |
| Installation fails | Check your internet connection (the installer downloads its components, PostgreSQL included), delete the `node_modules` folder and run the installer again. |
| "easyCRMLite pg is already open, in another window" | Use that window, or close it and start again. |
| "Port 3000 is already in use" | easyCRMLite pg, or easyCRMLite 2.10, is already running in another window. Close it and start again. |
| "Your easyCRMLite data could not be copied" | Open `crm.db` once with easyCRMLite 2.10, close it, and start easyCRMLite pg again. The message says what differed. |
| My contacts are missing after an update | The new folder was started without your `data` folder. Close it, copy `data` from the old folder into the new one (replace the empty one), and start again. |
| The page doesn't open by itself | Open <http://localhost:3000> in your browser. |
| Changes don't show after an update | Hard-refresh the page: `Ctrl+F5` (Windows) or `Cmd+Shift+R` (Mac). |

## Known limitations

- Single user, no login: anyone who can use your computer can open easyCRMLite pg.
- easyCRMLite pg does not read your email: it does not see the messages you send or receive. The online version, easyCRM, does.
- New documents are web links; files on your computer attached in 2.10 still open.
- Tags cannot contain a comma (commas separate tags).
- All contacts load at once; comfortable up to a few thousand.

## easyCRMLite 2.10 (SQLite)

easyCRMLite 2.10.0 remains available, frozen as it was published: on the **Releases** page, open **V2.10.0** and download **`easyCRM-v2.10.0.zip`**. Its installation and use are described in the README inside that ZIP.

👉 <https://github.com/antoniospecchia/easyCRM/releases/tag/V2.10.0>

## Open source: change it if you like

The program in the ZIP is the code itself, readable. The MIT licence lets you use it, change it and pass it on, also commercially, as long as the licence stays with it. If you change it, know that:

- **An update is a new folder**, so your changes are not in it: you have to make them again. Keep a copy of them.
- **If you change the database**, a new version may not open your data. Save a backup first.
- We cannot look into faults that come from the changes.

easyCRM, the online version, is a separate product with a licence of its own.

## Need help?

Support is not provided, and it should not be needed: easyCRMLite and easyCRM are made to be installed and used on your own. If you really need some, write to **contact@easycrm.me** and we will evaluate what we can do.

## Need it for several people, or on your phone?

**[easyCRM](https://github.com/antoniospecchia/easyCRM-online)** is the online version: everything in easyCRMLite pg, plus several users with roles, access from your phone, and your email and calendar meetings in each contact's history. It is a separate product, for sale to businesses:

- **£100, paid once.** No subscription, any number of users, and updates are free.
- **You install it, on hosting of your own.** Hosting and installation are not included in the price. You pay when you have seen that it runs.
- **It is yours alone**: your copy, your server, your database. Nobody else's data is in it, and we have no access to it.
- **Your data moves with you**: the backup of easyCRMLite pg (or the `crm.db` of easyCRMLite 2.10) goes into easyCRM, with companies, deals, tasks and history, and every value is checked.

👉 **Download it and see how it works: <https://github.com/antoniospecchia/easyCRM-online>**

What it needs, and what it does:

- **Server:** any hosting that runs Node.js apps, from a shared hosting plan to a private server
- **Database:** PostgreSQL 17 or newer on that server, a database of your own
- **Engine:** Node.js 22.13 or newer
- **Access:** from any browser, on a computer or a phone; no app to install
- **Sign-in:** personal accounts with roles (admin, user, edit-only user); admins confirm with a code on their phone; trusted devices stay signed in for 30 days
- **Email:** works with mailboxes on your own domain hosted by a standard mail provider (IMAP access with a password, as most hosting companies give). Sent and received messages appear in each contact's history. **Gmail, Google Workspace and Outlook / Microsoft 365 are not integrated at present**, even when they run on your own domain
- **Files on your computer** attached to contacts in easyCRMLite 2.10 do not open online: only web links do

## Credits

Created by **Antonio Specchia** — <https://easycrm.me>
Published by Strategic Links London Ltd.
Built with Node.js, Express and plain JavaScript: easyCRMLite pg and easyCRM on PostgreSQL, easyCRMLite 2.10 on SQLite.

Bug reports and ideas: <https://github.com/antoniospecchia/easyCRM/issues>
