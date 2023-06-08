## Contents <!-- omit in toc -->

- [Deployment](#deployment)
    - [Smart Group: Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key)
    - [Policy: Install Escrow Buddy on Macs without a valid FileVault key](#policy-install-escrow-buddy-on-macs-without-a-valid-filevault-key)
    - [Policy: Configure Escrow Buddy to regenerate FileVault key at next login](#policy-configure-escrow-buddy-to-regenerate-filevault-key-at-next-login)
- [Authorization database maintenance](#authorization-database-maintenance)
    - [Extension attribute: Escrow Buddy authdb status](#extension-attribute-escrow-buddy-authdb-status)
    - [Smart Group: Escrow Buddy installed but not in authorization database](#smart-group-escrow-buddy-installed-but-not-in-authorization-database)
    - [Policy: Reconfigure Escrow Buddy in authorization database](#policy-reconfigure-escrow-buddy-in-authorization-database)
- [Removal](#removal)
- [Other Jamf tips](#other-jamf-tips)
    - [Getting Escrow Buddy version](#getting-escrow-buddy-version)
    - [Detecting escrow recidivism](#detecting-escrow-recidivism)
    - [Tracking FileVault escrow metrics](#tracking-filevault-escrow-metrics)
        - [Advanced computer search: Valid FileVault PRK Escrowed](#advanced-computer-search-valid-filevault-prk-escrowed)
        - [Advanced computer search: No valid FileVault PRK Escrowed](#advanced-computer-search-no-valid-filevault-prk-escrowed)

## Deployment

For initial deployment of Escrow Buddy, Jamf administrators can follow this template:

### Smart Group: Active Macs without a valid FileVault key

- **Criteria**:
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is not]` &nbsp; `[Valid]`

### Policy: Install Escrow Buddy on Macs without a valid FileVault key

- **Package**: Latest Escrow Buddy package downloaded from [this page](https://github.com/macadmins/escrow-buddy/releases/latest)
- **Scope**: [Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key) smart group (see above)
- **Frequency**: Once per computer
- **Trigger**: Check-in

### Policy: Configure Escrow Buddy to regenerate FileVault key at next login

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

- **Criteria**:
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[Last Enrollment]` &nbsp; `[more than x days ago]` &nbsp; `[1]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is not]` &nbsp; `[Valid]`

### Policy: Reconfigure Escrow Buddy in authorization database

- **Package**: Latest Escrow Buddy package downloaded from [this page](https://github.com/macadmins/escrow-buddy/releases/latest)
- **Scope**: [Active Macs without a valid FileVault key](#smart-group-active-macs-without-a-valid-filevault-key) smart group (see above)
- **Frequency**: Once per computer
- **Trigger**: Check-in


## Removal

To uninstall Escrow Buddy using Jamf, you can use a once-per-computer policy with the following script attached:

```sh
#!/bin/bash

AuthDBTeardown() {
    # Create temporary directory for storage of authorization database files
    # Using hyphen to prevent escape issues in PlistBuddy commands
    EB_DIR="${TMPDIR:=/private/tmp}/com.netflix.Escrow-Buddy"
    mkdir -pv "$EB_DIR"
    AUTH_DB="$EB_DIR/auth.db"

    # Output current loginwindow auth database
    echo "Reading system.login.console section of authorization database..."
    /usr/bin/security authorizationdb read system.login.console > "$AUTH_DB"
    if [[ ! -f "$AUTH_DB" ]]; then
        echo "ERROR: Unable to save the current authorization database."
        exit 1
    fi

    # Check current loginwindow auth database for desired entry
    if ! grep -q '<string>Escrow Buddy:Invoke,privileged</string>' "$AUTH_DB"; then
        echo "Escrow Buddy is not configured in the loginwindow authorization database."
        return
    fi

    # Create a backup copy
    cp "$AUTH_DB" "$AUTH_DB.backup"

    echo "Removing Escrow Buddy from authorization database..."
    INDEX=$(/usr/libexec/PlistBuddy -c "Print :mechanisms:" "$AUTH_DB" 2>/dev/null | grep -n "Escrow Buddy:Invoke,privileged" | awk -F ":" '{print $1}')
    if [[ -z $INDEX ]]; then
        echo "ERROR: Unable to index current loginwindow authorization database."
        exit 1
    fi

    # Subtract 2 from the index to account for PlistBuddy output format
    INDEX=$((INDEX-2))

    # Remove Escrow Buddy mechanism
    /usr/libexec/PlistBuddy -c "Delete :mechanisms:$INDEX" "$AUTH_DB"

    # Save authorization database changes
    if ! security authorizationdb write system.login.console < "$AUTH_DB"; then
        echo "ERROR: Unable to save changes to authorization database."
        exit 1
    fi
}

# If in-bundle AuthDB teardown script exists on disk, prefer using that
echo "Removing Escrow Buddy from authorization database..."
"/Library/Security/SecurityAgentPlugins/Escrow Buddy.bundle/Contents/Resources/AuthDBTeardown.sh" || AuthDBTeardown

echo "Deleting Escrow Buddy bundle..."
rm -rf "/Library/Security/SecurityAgentPlugins/Escrow Buddy.bundle"

echo "Forgetting receipt..."
pkgutil --forget "com.netflix.Escrow-Buddy" 2>/dev/null

echo "Escrow Buddy successfully uninstalled."
```

## Other Jamf tips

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

### Detecting escrow recidivism

Jamf users have reported that Macs that previously showed a "valid" FileVault recovery key can occasionally change to "invalid" or "unknown." The reasons for this aren't always clear, but if you set up the [Configure Escrow Buddy to Regenerate FileVault key at next login](#policy-configure-escrow-buddy-to-regenerate-filevault-key-at-next-login) policy as shown above, with frequency set to Weekly, Jamf will take care of communicating to Escrow Buddy that a new key generation is needed at next login.

If additional metrics are desired, you can replace the one-line `defaults write` command shown above with this script in the policy payload:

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

- **Criteria**:
    - `[Managed]` &nbsp; `[is]` &nbsp; `[Managed]`
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is]` &nbsp; `[Valid]`

#### Advanced computer search: No valid FileVault PRK Escrowed

- **Criteria**:
    - `[Managed]` &nbsp; `[is]` &nbsp; `[Managed]`
    - `[Last Check-In]` &nbsp; `[less than x days ago]` &nbsp; `[30]`
    - `[and]` &nbsp; `[FileVault 2 Partition Encryption State]` &nbsp; `[is]` &nbsp; `[Encrypted]`
    - `[and]` &nbsp; `[FileVault 2 Individual Key Validation]` &nbsp; `[is not]` &nbsp; `[Valid]`

You can use the Jamf API to record the total membership of the above groups daily during your FileVault remediation initiative, and use the resulting data to show progress over time.
