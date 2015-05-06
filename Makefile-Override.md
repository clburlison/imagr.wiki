The included [``Makefile``](https://github.com/grahamgilbert/imagr/blob/master/Makefile) has a handful of defaults that you might wish to override. Although, you can do this via command line arguments it is much easier to do so with the creation of a ``config.mk`` file. This file needs to be located at the root of this project next to the ``Makefile``.


* ``URL`` - The URL to your Imagr Configuration plist.
* ``APP`` - The path to your OS X installer.
* ``OUTPUT`` - The output path of your NBI file.
* ``NBI`` - The output name of your NBI file.
* ``ARGS`` - Arguments passed to AutoNBI. Make sure and include ``-p`` at minimum as python is needed for Imagr. For a full list of available arguments visit [AutoNBI project page](https://bitbucket.org/bruienne/autonbi/src/).
* ``BUILD`` - Variable to use the latest Github [release](https://github.com/grahamgilbert/imagr/releases) for building a Netboot set or local developmental code.   
Options: _Release_ OR _Testing_

``` bash
# Defaults
URL="http://192.168.178.135/imagr_config.plist"
APP="/Applications/Install OS X Yosemite.app"
OUTPUT=~/Desktop
NBI="Imagr"
ARGS=-e -p
BUILD=Release
```

Sample ``config.mk``:

``` bash
URL="http://10.10.0.134/imagr_config.plist"
APP="/Applications/Install OS X Mavericks.app"
OUTPUT="/Volumes/data/temp"
NBI="MavImagr"
ARGS="-e -p -r" # Enable Netboot set, include python, include ruby
BUILD=Testing
```
