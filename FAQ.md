This page contains common questions relating to aspects of Escrow Buddy usage.

- [Basic usage](#basic-usage)
    - [How long after login should the recovery key appear in my MDM?](#how-long-after-login-should-the-recovery-key-appear-in-my-mdm)
    - [What happens to the old recovery keys I have stored elsewhere?](#what-happens-to-the-old-recovery-keys-i-have-stored-elsewhere)
    - [What if a user wants to have a copy of their own key?](#what-if-a-user-wants-to-have-a-copy-of-their-own-key)
    - [Is there any harm in leaving Escrow Buddy installed after the FileVault key has been escrowed successfully?](#is-there-any-harm-in-leaving-escrow-buddy-installed-after-the-filevault-key-has-been-escrowed-successfully)
- [Advanced usage](#advanced-usage)
    - [How do I view Escrow Buddy's logs?](#how-do-i-view-escrow-buddys-logs)
    - [After a macOS update/upgrade, Escrow Buddy is no longer in the authorization database. Why?](#after-a-macos-updateupgrade-escrow-buddy-is-no-longer-in-the-authorization-database-why)
- [MDMs and other tools](#mdms-and-other-tools)
    - [Does Escrow Buddy work with any MDM?](#does-escrow-buddy-work-with-any-mdm)
    - [Does Escrow Buddy support escrowing keys to a Crypt Server or non-MDM location?](#does-escrow-buddy-support-escrowing-keys-to-a-crypt-server-or-non-mdm-location)
    - [Can I use the standalone Crypt agent in place of Escrow Buddy?](#can-i-use-the-standalone-crypt-agent-in-place-of-escrow-buddy)
    - [What if my MDM cannot run scripts or install packages?](#what-if-my-mdm-cannot-run-scripts-or-install-packages)

---

## Basic usage

### How long after login should the recovery key appear in my MDM?

After login, the key will be stored locally until the next `SecurityInfo` MDM command. The response to this command will store the recovery key in MDM. The timing of this command/response varies by MDM vendor. See the [Troubleshooting](#was-the-pre-escrow-dat-file-created) section below for details.

### What happens to the old recovery keys I have stored elsewhere?

Once a new key is generated, the old key is no longer valid. You can discard them.

### What if a user wants to have a copy of their own key?

Power users can use the fdesetup binary to generate a new key visible to them, which will _also_ be escrowed to MDM.

    sudo fdesetup changerecovery -personal

### Is there any harm in leaving Escrow Buddy installed after the FileVault key has been escrowed successfully?

No, although you may want to be proactive about testing new releases of macOS to ensure Escrow Buddy (and any other authorization plugins you use) continues working as expected.

---

## Advanced usage

### How do I view Escrow Buddy's logs?

Escrow Buddy logs useful information to the macOS unified log during the login process. To view this in real time (typically while connected via SSH from another device), use this command:

    log stream --level debug --predicate 'subsystem == "com.netflix.Escrow-Buddy"'

Or to view the logs retroactively, use this command:

    log show --predicate 'subsystem == "com.netflix.Escrow-Buddy"' --style syslog --debug --info --last 24h

(Adjust `24h` to the desired timeframe.)

### After a macOS update/upgrade, Escrow Buddy is no longer in the authorization database. Why?

Some macOS updates and upgrades reset the authorization database to its default state, which will deactivate Escrow Buddy and prevent FileVault key generation upon next login.

Although this behavior adds friction to administering Escrow Buddy on your Macs, it's actually a great opportunity to test new macOS versions and ensure Escrow Buddy (or any authorization plugin) works as expected before reflexively re-enabling.

Once you've tested and are confident that Escrow Buddy works with the versions of macOS your company Macs are running, you can run this command (in root context) to re-enable Escrow Buddy in the authorization database:

    /Library/Security/SecurityAgentPlugins/Escrow\ Buddy.bundle/Contents/Resources/AuthDBSetup.sh

Tips for configuring this on various MDMs can be found in the [[Examples]] wiki page.

---

## MDMs and other tools

### Does Escrow Buddy work with any MDM?

Yes, as long as your MDM meets these requirements:

- supports FileVault recovery key escrow
- can deploy a configuration profile with the [FDERecoveryKeyEscrow](https://developer.apple.com/documentation/devicemanagement/fderecoverykeyescrow) payload
- has the ability to install packages and run shell scripts

### Does Escrow Buddy support escrowing keys to a Crypt Server or non-MDM location?

No. If you're using Crypt, you're already benefitting from automatic key remediation at the login window, and you don't need to use Escrow Buddy. Escrow Buddy is specifically for organizations who escrow their FileVault recovery keys in MDM.

### Can I use the standalone Crypt agent in place of Escrow Buddy?

Yes! If you're considering implementing Crypt in the future and want to get a head start on its deployment, the Crypt agent includes Escrow Buddy's key remediation feature, along with numerous other features like FileVault enablement and key rotation after usage.

Escrow Buddy is meant for organizations who only want the basic feature of remediating missing recovery keys at the login window, without the codebase and documentation associated with other features of Crypt.

### What if my MDM cannot run scripts or install packages?

If your MDM doesn't have a local agent that it uses for running scripts and installing packages, you may want to look into using the InstallEnterpriseApplication command to install a tool like Munki during your Mac provisioning process. Munki can be used in tandem with an MDM to deploy software and scripts. See specific details [[here|Munki]].
