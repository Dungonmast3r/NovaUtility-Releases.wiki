# NovaUtility user guide

NovaUtility brings system information, app discovery, Windows maintenance, and supported optimization tools into one desktop application.

**Windows 10 and Windows 11 · 64-bit**

[Download the latest release](https://github.com/Dungonmast3r/NovaUtility-Releases/releases/latest) · [Website](https://novautility.online) · [Report an issue](https://github.com/Dungonmast3r/NovaUtility-Releases/issues)

## Download and first launch

1. Open the latest release linked above.
2. Under **Assets**, download the versioned **NovaUtility-…-win-x64.zip** application package.
3. Right-click the ZIP and choose **Extract All**.
4. Open the extracted folder and launch **NovaUtility.exe**. Keep all extracted files together.

GitHub's automatically generated **Source code** archives are not the application download. WinRAR may be associated with ZIP files; its icon does not change the archive format.

If Windows blocks a download or launch, review the warning and verify the download source before proceeding. Some system operations require administrator permission.

## Find a tool

Press **Ctrl+K** to focus the navigation search. Search for a page or a tool, such as **DNS cache**, **Winsock**, **System File Checker**, or **temporary files**.

Selecting a named tool result opens its page, scrolls to the matching control, and briefly highlights it. Page results open the page. Search does not run maintenance actions.

## Dashboard

View CPU, GPU, memory, storage, and other system information. Live readings refresh regularly; stable system details are cached to reduce repeated scanning. Returning to the page refreshes its information.

## Apps

Browse the Nova catalogue or use **WinGet Search** to discover applications. The catalogue appears while app-status checks run in the background. Review the selected application and confirmation before installing it.

## Optimize

Use available Windows settings shortcuts and temporary-file cleanup. Supported tweaks record their original state for restoration. The page includes restore-point creation and Nova change history.

Backup and undo apply to supported changes, not every possible maintenance operation. Read each tool's description before applying it. Advanced options depend on the **Advanced Tools** setting.

## Debloat

Search the available applications and tweaks. Review what each action changes before applying it. Restoration depends on the specific action and available backup; removing an application is not the same as toggling a reversible setting.

## Registry maintenance

Scan supported registry locations, review findings and their risk information, and use the provided backup and cleaning controls. A finding is not proof that it causes a problem. Avoid making changes you do not understand.

## Repair

The Repair page includes:

- Windows Health Repair: DISM checks and repair when needed, followed by System File Checker and an online disk scan.
- Individual System File Checker, Windows image, and system-drive checks.
- DNS-cache flushing and Winsock/TCP-IP reset tools.
- Windows Store cache reset and Windows settings shortcuts.

Follow the live progress and output panel. Review the final result and any restart instructions. Repair history lets you inspect previous output and export reports. Some operations take time or affect connectivity; do not assume every operation can be undone.

## Updates

The **Updates** page checks supported installed applications through WinGet and provides access to Windows Update.

To check for a newer **NovaUtility** release, go to **Settings → NovaUtility updates → Check for updates**. The release-page button opens GitHub; NovaUtility does not automatically install its own updates.

To update NovaUtility, close the running app, download the new Windows ZIP, extract it into a new folder, and launch the new copy. Update any shortcuts you created to point to that copy.

## Startup and settings

Use **Startup** to review startup entries and the controls available for each entry. Settings includes themes, launch-at-startup preferences, confirmation prompts, and advanced-tool visibility.

Application settings and supported undo records are stored under your Windows local application-data folder, in **NovaUtility**. They are separate from the extracted application folder.

### Save recovery

From version 0.6.6, settings and optimization/debloat undo records are written to a temporary replacement before the saved file is replaced. A previous valid file is retained as a recovery copy. If a main file is missing or contains malformed JSON, loading can fall back to that copy.

Recovery requires an available valid copy and may restore the previous saved state. It is not a replacement for a Windows backup. Avoid manually deleting or editing undo records you may need later.

## Troubleshooting

**The app will not start:** confirm you downloaded the Windows application ZIP and extracted all files. Record any error message and your Windows version.

**App status checks or update checks fail:** check your connection, then retry. WinGet-dependent features also require working WinGet access. A failed NovaUtility update check does not establish that your version is current.

**A repair fails:** inspect its output and export the repair report. Include the operation and error when reporting it; avoid repeatedly running unrelated repairs.

**Search does not find something:** try the page name or a shorter tool name. Search covers its configured page and tool list, not all installed applications or every line of page text.

## Help and feedback

Open **Help and feedback** in the navigation bar. It links to the README and existing issues, and can open bug-report or feature-suggestion drafts with your app version included.

A GitHub account is required to submit an issue. Reports are public. Before submitting, review the draft and remove personal information from logs and screenshots.

For a useful bug report, include:

- NovaUtility version and Windows version.
- What you were trying to do.
- Steps to reproduce the problem.
- Expected and actual results.
- Relevant error messages or a redacted repair report.

## Verify a download

When a release includes **SHA256SUMS.txt**, compare its ZIP checksum with a locally calculated SHA-256 checksum. Matching values confirm that the downloaded bytes match the published checksum; they do not independently establish that software is trustworthy.

## Support

NovaUtility is available without a purchase. Optional support is available through [PayPal](https://paypal.me/Dungonmast3rGaming). You can also help by reporting bugs and sharing useful feedback.
