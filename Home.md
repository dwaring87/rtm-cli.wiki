## Usage

For more detailed usage information, refer to the:

- [**Command Reference**](./Command-Reference) - Full usage information on all built-in options and commands

- [**Configuration Reference**](./Configuration-Reference) - Full information on customization and configuration

- [**Plugin Reference**](./Plugin-Reference) - Full documentation on installing and using third-party plugins, which add additional commands to RTM CLI.


## Creating Commands

There are multiple ways to contribute new commands to `rtm-cli`.

- If you think the command would be helpful to most `rtm-cli` users, then consider creating a pull request that 
adds the command directly to this project.  All commands are individual JavaScript files in the `/src/cmd/` 
directory of this project.

- If you want to distribute your command(s) independently, then consider creating a Node module that can be used 
by `rtm-cli` to import your command(s) as a plugin.  A plugin can include a single command or a bundle of multiple 
commands.  By packaging your command as a Node module, users can easily install your plugin via `npm`.

- If you don't plan on distributing your command, the easiest way to add a plugin is as a single JavaScript file in the default plugin directory (`~/.rtm.plugins/`) or referenced in the `plugins` directive of your configuration file.


### Command Documentation

- [**Command Structure**](./Command-Structure) - documentation on the structure of a command

- [**Utility Functions**](./Utility-Functions) - documentation on the available utility functions provided by the `rtm-cli` module

- [**RTM API Documentation**](https://dwaring87.github.io/rtm-api/) - internally, RTM CLI uses the `rtm-api` package for 
making and handling API requests to the RTM API Server.  View the [RTM API Documentation](https://dwaring87.github.io/rtm-api/) for more information and the [RTM API Wiki](https://github.com/dwaring87/rtm-api/wiki) for example usages.

- [**Plugin Example**](https://github.com/dwaring87/rtm-cli-plugin-example) - An example plugin containing two commands and packaged as a Node module.
