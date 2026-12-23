# Installation and removal — Markdown Reader Windows 1.0.1

## Requirements
- Windows 11 x64 and Microsoft Edge WebView2 Evergreen Runtime.
- A writable per-user application folder and local application data folder.
- No separate .NET installation is required: the distribution includes the .NET 10 runtime.
- No administrator privileges are required for extraction, normal use or optional Explorer registration. Installing a missing WebView2 runtime may require administrator approval depending on local policy.

## Recommended: graphical installer (v1.0.1)
1. Download MarkdownReaderWindows-1.0.1-Setup.exe and SHA256SUMS.txt from the official release.
2. Run Setup.exe, review the license, and select optional desktop shortcut and Markdown Open with registration.
3. Launch from the Start menu. Accept the application license if prompted.
4. To upgrade, close the reader and run the newer installer. To uninstall, use Windows Settings > Apps > Installed apps. Settings are retained. No PowerShell is required.

If you previously extracted the portable ZIP, choose a separate installation folder rather than mixing installations.

## Portable installation
1. Obtain the Windows x64 ZIP and its SHA256SUMS.txt from the official public release or approved CI artifact. For a CI artifact, extract the outer artifact first.
2. In PowerShell, from the folder containing the application ZIP and checksum file, verify the ZIP:

```powershell
$zip = 'MarkdownReaderWindows-1.0.1-win-x64.zip'
$line = @(Get-Content -LiteralPath '.\SHA256SUMS.txt' | Where-Object {
    $_ -match ('^[a-fA-F0-9]{64}  ' + [regex]::Escape($zip) + '$')
})
if ($line.Count -ne 1) { throw 'Missing or ambiguous ZIP checksum' }
if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne ($line[0] -split '  ',2)[0]) {
    throw 'ZIP checksum mismatch'
}
Write-Host 'ZIP checksum verified'
```

Checksums detect corruption; they do not establish publisher identity. Obtain the archive and checksum through a trusted channel. Do not bypass Windows security warnings or organizational policy.

3. Extract the ZIP into a new user-owned folder, for example `%LOCALAPPDATA%\Programs\MarkdownReaderWindows`. Keep all files and subfolders together. Do not run the executable inside the ZIP.
4. Launch MarkdownReaderWindows.exe. Review and accept the end-user license agreement on first launch. Open a Markdown document using Open File. Supported document types include .md, .markdown, .mdown, .mdc and .txt. The reader does not edit source documents.

## Optional Explorer integration
From a normal PowerShell window in the extracted folder:

```powershell
.\Register-MarkdownReader.ps1
```

This registers .md and .markdown for the current user without changing existing defaults. Right-click a document, choose Open with, then Markdown Reader Windows. Choose Just once to preserve the current default. To intentionally change defaults, use Windows Settings > Apps > Default apps. No registry editing is required.

If scripts are blocked, consult your administrator or applicable execution policy; registration is optional and direct launch remains available.

## Move or upgrade
Close all instances. Extract the new version into a separate folder; do not mix runtime files from different releases. If Explorer integration was enabled, run the new folder's registration script to update the registered executable path. Verify direct launch and Explorer opening before removing the old folder. Settings are shared across versions for the current user; back up settings.json before upgrading.

## Uninstall the portable version
1. Close all instances.
2. If Markdown Reader is your default app, select a different default in Windows Settings first.
3. If registered, run .\Unregister-MarkdownReader.ps1 from the extracted folder in normal PowerShell. It removes the owned ProgID and its OpenWithProgids entries, not other applications' entries. Windows may retain Open with history.
4. Delete only the extracted application folder after checking that it contains no personal documents or exported PDFs you wish to keep.
5. Optional: retain settings for future use, or remove the per-user data folder `%LOCALAPPDATA%\MarkdownReaderWindows` after closing all instances and backing up anything needed. This removes settings.json (theme, recent paths, auto-reload, window bounds) and the WebView2 profile. It does not delete source documents stored elsewhere. Do not remove the shared WebView2 runtime merely to uninstall this reader.

## Troubleshooting and limitations
- If WebView2 initialization fails, install or repair the Evergreen Runtime from https://developer.microsoft.com/microsoft-edge/webview2/ using approved procedures.
- If Explorer opens an old installation, re-register from the intended folder. Use Open File or pass a quoted path directly to the executable if registration is unavailable.
- Missing, locked, unsupported or unreadable documents may display an error; correct the path or permissions and retry.
- Rendering assets are local; no CDN is required for Markdown rendering. WebView2 runtime servicing and explicitly opened external links may use the network.
- PDF export creates a new file and does not overwrite existing files.
- Third-party notices are under Assets/ThirdParty. The companion third-party source archive is separate from the application ZIP.
- Version 1.0.1 is unsigned. Windows may display publisher or reputation warnings. Follow your security policy. Testing did not include a pristine Windows installation.
