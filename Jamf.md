## Contents <!-- omit in toc -->

- [Deployment](#deployment)
    - [Profile: FileVault Escrow](#profile-filevault-escrow)
    - [Smart Group: Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key)
    - [Policy: Install Escrow Buddy on Macs without a valid FileVault key](#policy-install-escrow-buddy-on-macs-without-a-valid-filevault-key)
    - [Policy: Configure Escrow Buddy to regenerate FileVault key at next login](#policy-configure-escrow-buddy-to-regenerate-filevault-key-at-next-login)
- [Authorization database maintenance](#authorization-database-maintenance)
    - [Extension attribute: Escrow Buddy authdb status](#extension-attribute-escrow-buddy-authdb-status)
    - [Smart Group: Escrow Buddy installed but not in authorization database](#smart-group-escrow-buddy-installed-but-not-in-authorization-database)
    - [Policy: Reconfigure Escrow Buddy in authorization database](#policy-reconfigure-escrow-buddy-in-authorization-database)
- [Removal](#removal)
- [Other Jamf tips](#other-jamf-tips)
    - [Relevant product issues](#relevant-product-issues)
    - [Getting Escrow Buddy version](#getting-escrow-buddy-version)
    - [Speeding up time between key generation and escrow](#speeding-up-time-between-key-generation-and-escrow)
    - [Detecting escrow recidivism](#detecting-escrow-recidivism)
    - [Tracking FileVault escrow metrics](#tracking-filevault-escrow-metrics)
        - [Advanced computer search: Valid FileVault PRK Escrowed](#advanced-computer-search-valid-filevault-prk-escrowed)
        - [Advanced computer search: No valid FileVault PRK Escrowed](#advanced-computer-search-no-valid-filevault-prk-escrowed)

## Deployment

For initial deployment of Escrow Buddy, Jamf administrators can follow this template:

### Profile: FileVault Escrow

This profile ensures all new FileVault keys are escrowed to Jamf at next inventory update.

- **Security & Privacy** > **FileVault** > **Escrow Personal Recovery Key**:
    - **Scope**: All Computers
    - **Encryption Method**: Automatic
    - **Escrow Location Description**: (Your Company Name)

### Smart Group: Active Macs without a valid FileVault key

This smart group dynamically collects Macs that need a new FileVault recovery key generated and escrowed.

**NOTE**: See the [Relevant product issues](#relevant-product-issues) section for important information about the criteria below.

- **Criteria**:
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is not]` &nbsp; `[Valid]`

### Policy: Install Escrow Buddy on Macs without a valid FileVault key

This policy installs Escrow Buddy.

- **Package**: Latest Escrow Buddy package downloaded from [this page](https://github.com/macadmins/escrow-buddy/releases/latest)
- **Scope**: [Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key) smart group (see above)
- **Frequency**: Once per computer
- **Trigger**: Check-in

### Policy: Configure Escrow Buddy to regenerate FileVault key at next login

This policy configures the preference setting that tells Escrow Buddy to regenerate a new key upon next login (repeatedly, if the Mac stays within scope).

- **Files and Processes**: Execute command:
    ```
    defaults write /Library/Preferences/com.netflix.Escrow-Buddy.plist GenerateNewKey -bool true
    ```
    (Alternatively, put this command in a script and attach the script to the policy.)
- **Scope**: [Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key) smart group (see above)
- **Frequency**: Weekly
    - (Assumption: you have a daily or weekly policy that updates inventory)
- **Trigger**: Check-in

## Authorization database maintenance

Some macOS updates and upgrades reset the authorization database to its default state, which will deactivate Escrow Buddy and prevent FileVault key generation upon next login. See the [[FAQ]] page for details.

To resolve this with Jamf, you can use the following:

### Extension attribute: Escrow Buddy authdb status

This extension attribute determines whether Escrow Buddy is correctly configured in the macOS authorization database.

```sh
#!/bin/bash

DBENTRY="<string>Escrow Buddy:Invoke,privileged</string>"
if /usr/bin/security authorizationdb read system.login.console 2>/dev/null | grep -q "$DBENTRY"; then
    echo "<result>Configured</result>"
else
    echo "<result>Not Configured</result>"
fi
```

### Smart Group: Escrow Buddy installed but not in authorization database

This smart group dynamically collects Macs that need Escrow Buddy re-added to the authorization database.

- **Criteria**:
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[Packages Installed By Installer.app/SWU]` &nbsp; `[has]` &nbsp; `[com.netflix.Escrow-Buddy]`
    - `[and]` &nbsp; `[Escrow Buddy authdb status]` &nbsp; `[is]` &nbsp; `[Not Configured]`

### Policy: Reconfigure Escrow Buddy in authorization database

This policy reinstalls Escrow Buddy, which includes reconfiguration of the authorization database.

- **Package**: Latest Escrow Buddy package downloaded from [this page](https://github.com/macadmins/escrow-buddy/releases/latest)
- **Scope**: [Escrow Buddy installed but not in authorization database](#smart-group-escrow-buddy-installed-but-not-in-authorization-database) smart group (see above)
- **Frequency**: Once per week
    - (Assumption: you have a daily or weekly policy that updates inventory)
- **Trigger**: Check-in

## Removal

To uninstall Escrow Buddy using Jamf, you can use a once-per-computer policy with the [uninstall script here](https://github.com/macadmins/escrow-buddy/blob/main/scripts/uninstall.sh) attached.

## Other Jamf tips

### Relevant product issues

------

⚠️ NOTE:
As of September 2023, Jamf below 11.0.0 deployment and configuration of Escrow Buddy may be affected by the following Jamf product issue:

- **PI110992: FileVault Recovery Key switches from "Valid" to "Unknown" after an inventory update**
------

⚠️ NOTE:

edit -:as of 10/17/23 for jamf 11.0.0 release notes PI110992 has be fixed

https://learn.jamf.com/bundle/jamf-pro-release-notes-11.0.0/page/Resolved_Issues.html
-------
Be aware that this may result in Macs with valid escrowed keys being incorrectly regenerated and re-escrowed, if you use the `FileVault 2 Partition Encryption State` criterion in smart groups.

### Getting Escrow Buddy version

Default Jamf inventory collection does not collect versions of non-app bundles like authorization plugins. You can use this extension attribute to retrieve the installed version of Escrow Buddy.

```sh
#!/bin/bash

BUNDLE_PATH="/Library/Security/SecurityAgentPlugins/Escrow Buddy.bundle"
VERSION_KEY="CFBundleShortVersionString"

if [ -f "$BUNDLE_PATH/Contents/Info.plist" ]; then
    RESULT=$(defaults read "$BUNDLE_PATH/Contents/Info.plist" "$VERSION_KEY")
else
    RESULT="Not Installed"
fi

echo "<result>$RESULT</result>"
```

### Speeding up time between key generation and escrow

[This blog post](https://www.elliotjordan.com/posts/filevault-escrow-daemon/) provides a method of triggering `jamf recon` immediately after new FileVault keys are generated and ready to escrow.

### Detecting escrow recidivism

Jamf users have reported that Macs that previously showed a "valid" FileVault recovery key can occasionally change to "invalid" or "unknown." This may be because of the [product issue detailed here](#relevant-product-issues). If you set up the [Configure Escrow Buddy to Regenerate FileVault key at next login](#policy-configure-escrow-buddy-to-regenerate-filevault-key-at-next-login) policy as shown above, with frequency set to Weekly, Jamf will take care of communicating to Escrow Buddy that a new key generation is needed at next login.

If additional metrics are desired, you can replace the one-line `defaults write` command shown above with this script in the [policy](#policy-configure-escrow-buddy-to-regenerate-filevault-key-at-next-login) payload:

```sh
#!/bin/bash

DEST_PLIST="/Library/Preferences/com.netflix.Escrow-Buddy.plist"
VALUE=$(defaults read "$DEST_PLIST" GenerateNewKey 2>/dev/null)
if [[ "$VALUE" == "1" ]]; then
    echo "GenerateNewKey is already true."
    exit 0
fi

defaults write "$DEST_PLIST" GenerateNewKey -bool true
echo "Set GenerateNewKey to true."

/usr/libexec/PlistBuddy -c "Add GenerateNewKeySetWhen array" "$DEST_PLIST" 2>/dev/null
/usr/libexec/PlistBuddy -c "Add GenerateNewKeySetWhen:0 date \"$(date)\"" "$DEST_PLIST"
echo "Recorded current date: $(date)."
```

This will add a new `GenerateNewKeySetWhen` key to the Escrow Buddy prefs, which will store datestamps to an array each time a Mac receives the configuration from the Jamf policy. Macs with multiple datestamps in the array are likely candidates for investigation as to why valid keys become invalid.

### Tracking FileVault escrow metrics

For tracking progress towards successful escrow of your whole fleet's FileVault keys, you can use two mutually exclusive advanced computer searches.

#### Advanced computer search: Valid FileVault PRK Escrowed

**NOTE**: See the [Relevant product issues](#relevant-product-issues) section for important information about the criteria below.

- **Criteria**:
    - `[Managed]` &nbsp; `[is]` &nbsp; `[Managed]`
    - `[and]` &nbsp; `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is]` &nbsp; `[Valid]`

#### Advanced computer search: No valid FileVault PRK Escrowed

**NOTE**: See the [Relevant product issues](#relevant-product-issues) section for important information about the criteria below.

- **Criteria**:
    - `[Managed]` &nbsp; `[is]` &nbsp; `[Managed]`
    - `[and]` &nbsp; `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is not]` &nbsp; `[Valid]`

You can use the Jamf API to record the total membership of the above groups daily during your FileVault remediation initiative, and use the resulting data to show progress over time.
