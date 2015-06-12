#### DeployStudio Alternative Scripts

The following are scripts you can utilize to mimic items inside of DeployStudio Tasks. While DeployStudio can script many of these variables, please consider newer approaches/methodologies (MDM, MobileConfigs, Munki, etc.)

#### Active Directory Binding
```
This is a placeholder
```

#### Alert
```
This is a placeholder.
```

#### Automatic MDM Enrollment
```
This is a placeholder.
```

#### Configure Computer Settings
```
This is a placeholder.
```

#### Disk Image
```
Imagr is for deployment only.
```

#### File Copy
```
This is a placeholder.
```

#### Firmware Security
```
This is a placeholder.
```

#### Fusion Drive
```
This is a placeholder.
```

#### Generic Items
###### Imagr has this functionality built-in (you're here!)


#### Hostname Form
###### Imagr has this functionality built-in.

``` xml
<dict>
    <key>type</key>
    <string>computer_name</string>
</dict>
```

#### Licenses Form
```
This is a placeholder.
```

#### Localization
```
This is a placeholder.
```

#### Network Location Form
```
This is a placeholder.
```

#### New User Form
```
This is a placeholder.
```

#### Open Directory Binding
```
This is a placeholder.
```

#### Packages
###### Imagr has this functionality built-in.

Packages can be installed at first boot (the default -- ```<true/>```) or during a Imagr workflow run. Modify the ```first_boot``` key to install packages during the Imagr runtime:

``` xml
<dict>
    <key>type</key>
    <string>package</string>
    <key>url</key>
    <string>http://$IPADDRESS/$PackageName.pkg</string>
    <key>first_boot</key>
    <false/>
</dict>
```

#### Partitioning

Partitioning is built into Imagr. See [[Workflow Config#partition]]

#### Periodic NetBoot
```
This is a placeholder.
```

#### Restore

##### Preventative Volume Repair

``` xml
<dict>
  <key>type</key>
  <string>script</string>
  <key>content</key>
  <string>#!/bin/bash
echo "***** Repairing Permissions ..... *****"
echo ""

/usr/sbin/diskutil repairPermissions /

echo "***** Repairing Permissions - Done! *****"
echo ""
  </string>
</dict>
```

##### Convert Volume to CoreStorage

``` xml
<dict>
  <key>type</key>
  <string>script</string>
  <key>content</key>
  <string>#!/bin/bash
echo "***** Converting to CoreStorage ..... *****"
echo ""

/usr/sbin/diskutil cs convert disk0s2

echo "***** Converting to CoreStorage - Done! *****"
echo ""
  </string>
</dict>
```

#### Shutdown
###### Imagr has this functionality built-in.

``` xml
<key>restart_action</key>
<string>shutdown</string>
```

#### Software Update
``` xml
<dict>
  <key>type</key>
  <string>script</string>
  <key>content</key>
  <string>#!/bin/sh
# Variables
SUS="URLPATH"

echo "***** Configuring SoftwareUpdate CatalogURL ..... *****"
echo ""

/usr/bin/defaults write "{{target_volume}}/Library/Preferences/com.apple.SoftwareUpdate" CatalogURL $SUS
chmod 644 "{{target_volume}}/Library/Preferences/com.apple.SoftwareUpdate.plist"
/usr/sbin/chown root:admin "{{target_volume}}/Library/Preferences/com.apple.SoftwareUpdate.plist"

echo "***** Configuring SoftwareUpdate CatalogURL - Done! *****"
echo ""
  </string>
</dict>
```

#### Time
```
This is a placeholder.
```

#### Embedded Workflows
```
This is a placeholder.
```
