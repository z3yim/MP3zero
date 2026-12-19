# MP3zero — Privacy Policy

Terms version 1.0 · Effective 2026-12-17
Copyright © 2026 ZLM Software. All rights reserved.

## 1. Summary
MP3zero works on your PC. It has no account, no advertising, no analytics, no telemetry and no crash upload. Your audio files and their contents are never uploaded. ZLM Software does not collect, receive, sell or share personal data through MP3zero.

## 2. What MP3zero reads and writes on your PC
- The audio files and folders you add, drop or right-click, to remove their metadata. Their names stay the same.
- Its settings, in the Windows registry under HKEY_CURRENT_USER\Software\ZLM Software\MP3zero: language, theme, the right-click menu switch, the automatic update switch, the time of the last update check, the highest version seen, and the accepted terms version.
- A report of files that could not be cleaned (their paths and the reason), in %LOCALAPPDATA%\ZLM Software\MP3zero\Logs\last-report.txt. It is replaced on the next run that skips a file and never leaves your PC.
- Update downloads (GitHub edition only), in %LOCALAPPDATA%\ZLM Software\MP3zero\Updates.
- Your Windows display language and app theme, to show MP3zero in your language and colours.

## 3. Network use
MP3zero has two editions. They clean files in the same way and differ only in how they are updated.

**Microsoft Store edition.** It makes no internet connection of its own and has no update check. Microsoft Store downloads and installs its updates, under Microsoft's privacy statement: https://privacy.microsoft.com/privacystatement.

**GitHub edition** (installed with MP3zero-Setup). It connects to the internet only to check for and download its own updates:
- when "Check for updates automatically" is on (the default), at most once a day when the main window opens; and
- when you choose "Check for updates".
It sends a standard HTTPS request to api.github.com and, for a download, to github.com and GitHub's download servers. GitHub (a Microsoft company) receives your IP address and the program name "MP3zero-Updater", as with any web request, under its own privacy statement: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement. No file, path, tag or other personal data is sent. The right-click cleaning and the cleaning in the main window never use the network. You can turn the automatic check off in Settings > Updates.

## 4. Removing your data
Uninstalling the GitHub edition offers to delete its settings and data. You can also delete the registry key and the folder named above at any time. Windows keeps the Microsoft Store edition's settings and data inside the app's own package and deletes them when you uninstall it.

## 5. Children
MP3zero collects no personal data from anyone, including children.

## 6. Changes and contact
If this policy changes in a major way, MP3zero asks for your consent again. Contact: https://github.com/z3yim/.github (SUPPORT.md).
