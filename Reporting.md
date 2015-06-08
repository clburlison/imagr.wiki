**The following section refers to the development version. This is not in the current release version.**

Imagr can now send report information over HTTP via a POST request (there isn't currently an app released that will handle these reports - you're on your own to handle these).

To enable the reporting functionality, set the URL Imagr should send it's data to in the [configuration plist](App-Config) using the ``reporturl`` key.

Imagr will send the following data:

* ``status``: This will be one of the following: ``error``, ``in_progress`` or ``success`` depending on the current phase of the Imagr run.
* ``serial``: The serial number of the machine running Imagr (note, if you are running Imagr on another machine to the target, for example via target disk mode, Imagr will report the serial number of the Mac running Imagr).
* ``message``: A descriptive message about the current task being performed.