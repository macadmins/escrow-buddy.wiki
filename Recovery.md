Escrow Buddy has been designed and tested such that it shouldn't interfere with the process of logging in. If any of its functions fail, the intent is to continue through the rest of the login process.

However, like any macOS authorization plugin, there is a chance that things may not work as designed and normal login could be prevented (as indicated by the "no" shake when correct credentials are provided at the login window).

If this happens, the best remediation path is to use macOS Recovery mode to reset the authorization database by following these steps:

1. Enter macOS Recovery (see Apple's instructions for [Intel](https://support.apple.com/guide/mac-help/use-macos-recovery-on-an-intel-based-mac-mchl338cf9a8/mac) or [Apple Silicon](https://support.apple.com/guide/mac-help/macos-recovery-a-mac-apple-silicon-mchl82829c17/mac) Macs).

1. Once in Recovery, open **Disk Utility**.

1. Select **Macintosh HD** (or the name of the startup disk) and click **Mount**. Enter a FileVault password when prompted.

1. Quit Disk Utility, then choose **Terminal** from the **Utilities** menu.

1. Run this command:

        cd "/Volumes/Macintosh HD/var/db" && rm -v auth.db*

    Substitute the name of the startup disk if it's not Macintosh HD. If the command is successful, you'll see these filenames in the output:

        auth.db
        auth.db-shm
        auth.db-wal

1. Quit **Terminal**, then choose **Restart** from the **Apple** menu. You should be able to log in normally.
