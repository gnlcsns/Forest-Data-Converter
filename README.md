🌳 Forest Converter

Take your focus history with you. Forest Converter turns the CSV exported by the Forest app into files you can import into time tracking apps, calendars and spreadsheets.

It is a single HTML page with no installation, account or server.

Unofficial tool. Not affiliated with, or endorsed by, Forest or its developer.

How to use it
Export your data from Forest as a CSV file.
Open the page and load the file.
Optionally, pick a start date and time to export only newer sessions.
Type the name of the app or website you're moving to.
Fill in any requested details and download the converted file.
Supported formats
Target	Output	Notes
Toggl Track	CSV	Requires workspace admin
Everhour	Toggl-format CSV	
Clockify	CSV	Time entry import needs a paid plan
Kimai	CSV	Needs the Importer plugin
Harvest	CSV	Start and end times are kept in the notes
Google, Apple, Outlook, Proton, Thunderbird calendars	ICS	One event per session
Excel, Google Sheets, Numbers, LibreOffice, Notion, Airtable	CSV	Keeps all original Forest columns
JSON	JSON	All original fields plus duration in seconds
Anything else	Custom CSV	Paste the app's header row and match the columns

Import rules and plans can change, so check your app's documentation. Imports into the target apps have not been tested end to end. Try a test workspace or a new calendar first.

Your data
Your CSV is processed in your browser and is not uploaded by this page.
The date of your last export is saved in your browser's local storage, so the next export can skip older sessions. It records the download, not a successful import.
The page loads its font from Google Fonts. Without a connection, it uses your device's font.
Never commit your own Forest export to this repository. It contains your personal study history.
Publish with GitHub Pages
Create a repository.
Upload convertitore-forest.html, renamed to index.html, together with this README.md.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, select main and / (root), then save.
After a few minutes, your page is available at https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/.
Known limitations
On iPhone, opening an .ics file from Files may only show a preview. Importing from Calendar on a Mac is usually easier.
Apps with their own CSV rules may round times or drop fields that have no matching column.
There is no automatic sync with Forest: export a new CSV whenever you want to add sessions.
