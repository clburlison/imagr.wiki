Imagr has two separate configuration files. Each configuration is a plist file.

### Application configuration

The application configuration, ``com.grahamgilbert.Imagr.plist``, is responsible for informing Imagr where and how to locate workflows. [More information](App-Config)

### Workflow configuration

The workflow configuration, ``imagr_config.plist``, is located on a web server. This file's main purpose is the creation of workflows. Each workflow informs Imagr where to locate: Images, Packages, and Scripts. [More information](Workflow-Config)