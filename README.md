# StarNeco release assets

StarNeco is a Windows companion for Star Citizen. This repository distributes public release assets only; it does not contain application source or game artwork.

## Download the Windows x64 beta

[StarNeco 0.6.0 Beta 3](https://github.com/Anvilistic/starneco-releases/releases/tag/v0.6.0-beta.3) is the current public WinUI test release. Download [Setup](https://github.com/Anvilistic/starneco-releases/releases/download/v0.6.0-beta.3/StarNeco-0.6.0-beta.3-Windows-x64-Setup.exe) and its [SHA-256 file](https://github.com/Anvilistic/starneco-releases/releases/download/v0.6.0-beta.3/StarNeco-0.6.0-beta.3-Windows-x64-Setup.exe.sha256). In PowerShell, run `Get-FileHash -Algorithm SHA256 .\StarNeco-0.6.0-beta.3-Windows-x64-Setup.exe` in the download directory and compare the result to the checksum before running Setup. The installer is 373303117 bytes; SHA-256 `b910c22cffa41fb00dc1ec8869e84877635f37ea911900ea4651621abe537b35`. A checksum does not establish publisher trust.

This is an unsigned prerelease for manual installation. Windows reputation and publisher trust policy (including Smart App Control) may block it. Clean installation, upgrade and rollback on stock Windows 11 remain unverified. Do not bypass Windows trust policy. No qualified automatic installation is offered. Stable 0.3.5 is a separate WPF channel and is not available from this repository.

Exit StarNeco from the tray before updating and privately back up your local profile and recordings. Run Setup under the same Windows account, using the existing beta folder if upgrading, and start **StarNeco Beta** from Start. Keep the backup and previous installer. Stable and beta share local data; run only one at a time. If Setup is blocked or fails, stop rather than attempting to override security settings.

In the app, choose your profile and game installation. **Start demo** works without the game. For actual telemetry use **Open game setup**, review changes, close the game before enabling telemetry, then start the selected build and spawn. Review Friends and Fleet sharing settings before sharing; use **Exit** from the tray to end the session.

For an already-onboarded profile, exit StarNeco and launch `StarNeco.WinUI.exe --compact-friends` from the installation directory to start in compact Friends mode. Full Restore opens Dashboard and Fleet graphics on demand within the same session and window. This is not an independent second window. See the release notes for known limitations and unverified live behavior.

## Other assets

Older 0.6.0 Beta 2, 0.5.0 Beta 12 and Beta 13 releases are historical. The QA transport prerelease contains inert text and its checksum only; it is not StarNeco, an installer or an update offer. Use the release above for the current public test.
