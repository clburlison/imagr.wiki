#### Extras
These scripts are admin provided to do common administrative tasks.

#### Munki
``` xml
<dict>
  <key>type</key>
  <string>script</string>
  <key>content</key>
  <string>#!/bin/sh
echo "***** Bootstrapping Managed Software Center ..... *****"
echo ""

/usr/bin/touch "{{target_volume}}/Users/Shared/.com.googlecode.munki.checkandinstallatstartup"

echo "***** Bootstrapping Managed Software Center - Done! *****"
echo ""
  </string>
</dict>
```
