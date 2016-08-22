# Configuration

esoTalk has many configurable options that allow you to get your forum working just the way you want. Some of the basic options can be set in the **Forum Settings** part of the Administration panel.

Configuration options specific to your esoTalk installation are stored in the config/config.php file. The installer will create this file and fill out your database information, forum title, and other essential values.

There are a number of more advanced options that you may wish to change. These are listed in the core/config.defaults.php. Writing your custom values options directly to this file is not recommended because your changes will be overwritten each time you upgrade esoTalk.

Instead, copy the line you wish to change, paste it in your forum's config/config.php file, and set your custom value there. For example, if you wish to turn debug mode on, add the following line to config/config.php:
`$config["esoTalk.debug"] = true;`