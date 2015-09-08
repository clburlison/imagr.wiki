# Mod Rewrite for Scripts
If you are hosting your Imagr masters/packages/scripts on a server that is already hosting other content, a mod_rewrite may be necessary to download items. Without a mod_rewrite, your Imagr clients may receive a 403 Forbidden result when attempting to pull down files.

The following is a simple modification that you can do.

```RemoveHandler cgi-script .py```