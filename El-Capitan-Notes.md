### Adding Bless NetBoot Servers
Starting with El Capitan, you can only bless to servers that are "trusted". In order to facilitate this, you can run a **first-boot false** script/package in your workflows. The following is an example of an embedded script.

Please note that this simple example will only work if your NBI was built with El Capitan 10.11.0 or higher.
```
<dict>
    <key>type</key>
    <string>script</string>
    <key>content</key>
    <string>#!/bin/bash
/usr/bin/csrutil netboot add 10.10.10.10
/usr/bin/csrutil netboot add 10.10.10.11
    </string>
    <key>first_boot</key>
    <false/>
</dict>
```

Alternatively, you could write a script and call it via URL or write a payload free package.