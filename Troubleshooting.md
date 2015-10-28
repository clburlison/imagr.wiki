**_This page is a work in progress_**

## Plist
Use the `validateplist` script.

## NetInstall Environment
When Imagr is running from a NetInstall environment, log information is stored on the NetInstalls system log. You can read log file with `tail`.

```bash
tail -f /var/log/system.log
```

Ctrl+C will stop it.

It might be necessary to read the entire output with other commands like `cat`, or the Console application if using NBICreator, in order to verify where an error might have occurred. 

## Post Image
After Imagr has completed any processes it completed while in the NetInstall environment a LaunchDaemon will take care of installing any scripts, packages, or renaming the computer at first boot if those settings were enabled in your [Workflow-Config](Workflow-Config). Any of these operations are stored in

```bash
/var/log/first-boot.log
```
