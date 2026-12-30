# easyCRM Lite — Simple, Private, Local CRM

**Open source** (MIT licence) · free to use, personally and commercially

Your own CRM, in an app for Windows and Mac. No account, no subscription, nothing else to install: your data stays on your computer.

> **More than one person, or on your phone too?** That is **[easyCRM](https://github.com/antoniospecchia/easyCRM-online)**, the online version for several users, on your own hosting. [What it adds](#need-it-for-several-people-or-on-your-phone)

<a id="download"></a>

## Download version 3.0.6

| Your computer | File |
|---|---|
| **Windows** 10 or 11 | **[easyCRM-3.0.6-Windows.exe](https://github.com/antoniospecchia/easyCRM/releases/download/V3.0.6/easyCRM-3.0.6-Windows.exe)** |
| **Mac with Apple silicon** (M1 or later) | **[easyCRM-3.0.6-Mac-Apple-silicon.zip](https://github.com/antoniospecchia/easyCRM/releases/download/V3.0.6/easyCRM-3.0.6-Mac-Apple-silicon.zip)** |
| **Mac with Intel** | **[easyCRM-3.0.6-Mac-Intel.zip](https://github.com/antoniospecchia/easyCRM/releases/download/V3.0.6/easyCRM-3.0.6-Mac-Intel.zip)** |
| **Linux** | [easyCRMLite pg 3.0.4](#the-last-zip-304), the last version as a ZIP |

Which Mac do you have? Open the Apple menu → **About This Mac**: it says *Chip* for Apple silicon, *Processor* for Intel. The app needs macOS 13 or later.

The Windows and Intel versions are new: if something does not work, please tell us at **contact@easycrm.me**.

**Your computer will warn you the first time.** easyCRM Lite is not registered with Apple and Microsoft yet, so they do not know it and ask you to approve it. Here is how, for each computer, by clicking or with one command.

### Windows

1. Open the file you downloaded. If the browser hesitates to keep it, choose **Keep**.
2. At "Windows protected your PC", click **More info**, then **Run anyway**.
3. easyCRM installs by itself, with no administrator password. You find it in the Start menu and on the Desktop.

**Or with one command:** open **PowerShell** from the Start menu, paste this and press Enter. It approves the file in your Downloads folder and opens it.

```powershell
$f = "$HOME\Downloads\easyCRM-3.0.6-Windows.exe"; Unblock-File $f; Start-Process $f
```

### Mac

1. **Download** the ZIP for your Mac from the table above, and open it: easyCRM appears beside it.
2. **Drag easyCRM onto Applications.** If you have an earlier version, choose **Replace**.
3. **Open it from Applications.** If your Mac opens it, you have finished.

**If your Mac blocks it**, close the message with **Done** (not "Move to Bin") and approve it in one of two ways:

- **By clicking:** go to **System Settings → Privacy & Security**, scroll down to the message about easyCRM, click **Open Anyway** and confirm.
- **With one command:** open **Terminal** (press Cmd + Space, type *Terminal*, press Enter), paste this and press Enter:

```bash
xattr -dr com.apple.quarantine /Applications/easyCRM.app && open /Applications/easyCRM.app
```

If Terminal warns you about pasting, choose **Paste Anyway**. From then on, easyCRM opens like any other app, and you can delete the ZIP.

### Is it safe to approve it?

Install or approve only what comes from this page: the commands above approve only easyCRM, and nothing else on your computer. The release notes show the fingerprint (SHA-256) of each file, so you can check that yours is the original, and the program is open source: anybody can read it.

## What it does

- **Deals and pipelines**: each opportunity links its people (with roles) and one company, and keeps its own history, tasks and documents. Pipelines per kind of business, with stages that have a timeframe and critical tasks; a board where deals move from stage to stage. When a deal enters a stage, the critical tasks of that stage are added to it; you decide what they are in **Settings → Pipelines**, or from the deal, with **Edit the tasks of this stage**. easyCRM Lite opens on Deals.
- **A page for every contact, company and deal**, with everything about it: going back returns you to the list as it was. Click a field to change it; Undo is offered for a few seconds.
- **Contacts** with role, occupation (from a list), email and personal email, phone, website, company, location, source, LinkedIn, Interaction (where the conversation stands, from a list, with a date) and tags
- **Campaigns**: tick what you sent to each person, with its day, one by one or on many people together; filters find who has not had one yet
- **Google Chat**: a button copies the address of a Gmail contact and opens Google Chat in your browser; for anybody else it is in the … menu
- **Leads and Contacts**: each person is a Lead (has not answered yet) or a Contact (the conversation has started); Leads have their own view. **Archive** keeps the list clean.
- **Companies** with their own email, phone, website and location; a company's page lists its contacts, leads, archived people and deals. A company also has its own notes, documents and postal address. Companies can be merged, tagged and deleted, and a contact that is really a company can become one.
- **Tasks** with a date and, if they need one, a time; on a deal, with one person or with everybody. An **interaction log** (calls, emails, meetings), **notes** with date and time, and **documents** as web links (Google Drive, Dropbox…)
- **Follow-up** 🔔: contacts you have not been in touch with for 30 days are flagged
- **Email from easyCRM Lite**: tick several people and click Email: your mail app opens with them in BCC, and easyCRM Lite offers to record it
- **Search** across everybody and every field; **Filters** saved on any field of people, companies or deals, built in lines with "and" / "or"
- **Bulk actions**: tag, archive, flag, add tasks, set a field or delete several records at once
- **Settings → Lists**: the values behind Interaction, Occupation, Source, Location, Role in a deal and Tags: add, rename, merge, reorder, delete, with a safety copy before each change
- **Safe imports** (CSV): every import is a batch you can show or undo; it fills empty fields only and lists anything else for you to decide
- **Exports and backup**: CSV of everybody, of an import or of a filter, and a backup of everything, saved on your **Desktop or in Downloads**, with **Show in Finder** (Explorer on Windows). **Restore** puts a backup back
- **Place names in their own language**: Milano, not Milan; Lefkosia and Lemesos in Cyprus


**How to use it, day by day:** the **User's Guide** is inside the app, in **Help → User's Guide**.

## Updating

1. **Make a backup**: **Settings → Exports and backup → Backup of everything → Save**.
2. **Close easyCRM.**
3. **Download** the new version. On Windows, open it. On a Mac, drag it onto Applications and choose **Replace**. If your Mac blocks it, [approve it](#mac) as the first time.

Your data is kept apart from the program, and stays where it is. easyCRM Lite also keeps a copy of it, as it was just before the last update.

### Coming from an earlier version

| You have | What to do |
|---|---|
| **3.0.4** (START-HERE) | Close it and open the app: it uses the same data. Then delete the old easyCRM icon from the Desktop. |
| **3.0.0 to 3.0.3** | Make a backup, close it and open the app. It finds your data, copies it and tells you where it found it. The old folder is not changed. If it does not find it, restore the backup. |
| **2.10** (SQLite) | Close it. In the app, open **Settings → Exports and backup** and, under **Restore from a backup**, choose the file `crm.db` in your old folder. Every value is compared. There is no way back to 2.10. |

## Your data

- Everything is in the folder **`easyCRMLite`** in your home folder: `data` is the CRM, `backups` the copy made before an update.
- **To back up**: **Settings → Exports and backup → Backup of everything → Save**. Keep the file somewhere that is not this computer.
- **To restore**: the same page, **Restore from a backup**. A safety copy of what was there is kept first, and every value is checked.
- easyCRM Lite sends nothing online. Links you click, and Google Chat, open in your browser or in your mail program.
- Before a merge, a list change, the deletion of an import or a restore, a **safety copy** of all the data is kept (the last 30).
- **To remove the program**: on Windows from Settings → Apps, on a Mac by moving easyCRM to the Bin. Your data stays until you delete the folder `easyCRMLite`.

### Importing contacts (CSV)

**Settings → Imports.** The first row must hold column names. Recognised columns: `Name`, `Role` (or `Job title`), `Occupation`, `Email`, `Personal email`, `Phone`, `Company`, `Website`, `Location` (or `City` and `Country`), `Source`, `Interaction`, `LinkedIn`, `Notes`, `Tags`, `Campaigns`. Only `Name` is required. Any other column is kept on the contact as "Other data". Each import is a batch you can find in **Settings → Imports**; it fills empty fields and lists differing values, and new companies that look like existing ones, for you to decide. Imported people start as Leads. Comma- or semicolon-separated files both work.

```
Name,Email,Phone,Company,Website,Notes,Tags
Jane Doe,jane@example.com,+44 20 1234 5678,ACME Ltd,https://acme.example,Met at expo,"client,vip"
```


## Troubleshooting

| Problem | What to do |
|---|---|
| "Windows protected your PC" | **More info → Run anyway**, or the [command](#windows). |
| Windows says that **Smart App Control** blocked it | This protection has no "Run anyway" for programs that are not registered. Use another computer, or wait for a registered version: we do not suggest turning it off. |
| "easyCRM Not Opened" on a Mac | Close the message with **Done** and approve it with **Open Anyway** in System Settings, or with the [command](#mac). |
| "easyCRM is already open" | An earlier version is open in a Terminal or black window. Close that window, then press **Try Again**. |
| My contacts are missing | See [Coming from an earlier version](#coming-from-an-earlier-version), or restore your backup. |

## Known limitations

- Single user, no login: anyone who can use your computer can open easyCRM Lite.
- It does not read your email. The online version, easyCRM, does.
- New documents are web links; files on your computer attached in 2.10 still open.
- Tags cannot contain a comma (commas separate tags).
- All contacts load at once; comfortable up to a few thousand.

## The last ZIP: 3.0.4

**[easyCRMLite pg 3.0.4](https://github.com/antoniospecchia/easyCRM/releases/tag/V3.0.4)** is the last version as a simple ZIP, for Linux and for anyone who prefers it. It needs **Node.js 22.13 or newer** (the LTS version from <https://nodejs.org>) and runs in a Terminal window. Its instructions are in the README inside the ZIP. On Linux, in the extracted folder:

```bash
chmod +x Linux/START-HERE-Linux.sh && ./Linux/START-HERE-Linux.sh
```

The older [easyCRMLite 2.10](https://github.com/antoniospecchia/easyCRM/releases/tag/V2.10.0), on SQLite, also remains available, unchanged.

## Open source: change it if you like

The MIT licence lets you use the program, change it and pass it on, also commercially, as long as the licence stays with it. The code is readable inside the app and inside the 3.0.4 ZIP. An update replaces the program, so keep a copy of your changes. If you change the database, a new version may not open your data. We cannot look into faults that come from the changes.

easyCRM, the online version, is a separate product with a licence of its own.

## Need help?

Support is not provided, and it should not be needed: easyCRM Lite and easyCRM are made to be installed and used on your own. If you really need some, write to **contact@easycrm.me** and we will evaluate what we can do.

## Need it for several people, or on your phone?

**[easyCRM](https://github.com/antoniospecchia/easyCRM-online)** is the online version: everything in easyCRM Lite, plus several users with roles, access from your phone, and your email and calendar meetings in each contact's history. It is a separate product, for sale to businesses:

- **£100, paid once.** No subscription, any number of users, and updates are free.
- **You install it, on hosting of your own.** Hosting and installation are not included in the price. easyCRM Lite is how you try it: the two work the same way.
- **It is yours alone**: your copy, your server, your database. Nobody else's data is in it, and we have no access to it.
- **Your data moves with you**: the backup of easyCRM Lite (or the `crm.db` of easyCRMLite 2.10) goes into easyCRM, with companies, deals, tasks and history, and every value is checked.

👉 **Download it and see how it works: <https://github.com/antoniospecchia/easyCRM-online>**

What it needs, and what it does:

- **Server:** any hosting that runs Node.js apps, from a shared hosting plan to a private server
- **Database:** PostgreSQL 17 or newer on that server, a database of your own
- **Engine:** Node.js 22.13 or newer
- **Access:** from any browser, on a computer or a phone; no app to install
- **Sign-in:** personal accounts with roles (admin, user, edit-only user); everybody confirms with a code on their phone; trusted devices stay signed in for 30 days
- **Email:** works with mailboxes on your own domain hosted by a standard mail provider (IMAP access with a password, as most hosting companies give). Sent and received messages appear in each contact's history, and new people can be added straight from an email. **Gmail, Google Workspace and Outlook / Microsoft 365 are not integrated at present**, even when they run on your own domain
- **Files on your computer** attached to contacts in easyCRMLite 2.10 do not open online: only web links do

## Credits

Created by **Antonio Specchia** — <https://easycrm.me>
Published by Strategic Links London Ltd.
Built with Electron, Node.js, Express, PostgreSQL (PGlite) and plain JavaScript.

Bug reports and ideas: **contact@easycrm.me**, or <https://github.com/antoniospecchia/easyCRM/issues>
