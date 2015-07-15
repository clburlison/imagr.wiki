A functional Imagr setup requires three main components: a Web Server, NetBoot server, and a python enabled NetBoot or NetInstall set. The proper setup of the web and netboot server will be left up to the reader.

### Web server
Any web server will work but for production purposes make sure you have a stable connection that can handle the load. Your web server will handle the distribution of packages and images, as such most of the traffic will come from this component. The web server must be available to the client machines without any authentication (either HTTPS or plain HTTP will work). The Web server hosts the [workflow configuration](https://github.com/grahamgilbert/imagr/wiki/Workflow-Config) that specifies how clients should be installed.

### Netboot server
This component can be run on OS X using Apple's [Server](https://itunes.apple.com/us/app/os-x-server/id883878097) app, or on Linux via JAMF's [NetSUS](https://jamfnation.jamfsoftware.com/viewProduct.html?id=180&view=info) utility, or via Pepijn Bruienne's [BSDPy](https://bitbucket.org/bruienne/bsdpy).

### NetInstall Set
The NetInstall set is the main component that allows Imagr to function. The recommended solution to create a NetInstall environment for Imagr is to use AutoNBI. A guide specific to the creation of such a set can be found [here](Automatic-Creation).

### Other components
Other requirements to using Imagr is an image you wish to restore to clients. The image is deployed using ASR over HTTP. An image that is produced by [AutoDMG](https://github.com/MagerValp/AutoDMG) will work perfectly. You might optionally wish to install packages and even scripts. 