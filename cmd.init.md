`vodbot init`

If it hasn't been run before, you can run `vodbot init --default` to set up the default configuration file. See the [configuration page](https://github.com/NotQuiteApex/VodBot/wiki/Configuration) on changing the default values.

If it hasn't been run before and you don't use the `--default` flag, it will ask a series of questions about how you want VodBot configured and how it should operate. The questions asked in the init process only asks about what channels VodBot should watch, some things about stage data, and where to store everything, so you should look at the configuration page on what all can be changed, and change it yourself if you feel so inclined.

This command does not need to be ran if you are using a preexisting configuration (like on the configuration page) and it is named and placed appropriately.

You can specify where the config will be made with the `--output <file_location>` parameter, with file location being where the config should be made. VodBot will warn you if there is a file at the location provided. If the location is not the default location, you will need to tell vodbot to run with that config with the `-c <file_location>` or `--config <file_location` parameter.

## Examples:
