All built-in RTM CLI commands are automatically parsed from the files in the `/src/cmd/` directory in the source code, where each file corresponds to a single command. 

Additionally, commands can be added to RTM CLI as a plugin.  A plugin can be as simple as a single JavaScript file or a full Node module that exports multiple commands.  See the [example RTM CLI plugin](https://github.com/dwaring87/rtm-cli-plugin-example) for an example plugin that provides two commands.

Each command is an Object that has a number of properties describing the command.


## Required Properties

At a minimum, the command must contain the following properties:


| Property | Type | Description |
| -------- | ---- | ----------- |
**command** | _string_ | The command definition that will be parsed by [commander](https://github.com/tj/commander.js)
**description** | _string_ | Command description that is displayed in the help output
**action** | _function_ | This is the function that will be executed when the command is called

### command

This is a string that will be parsed by [commander](https://github.com/tj/commander.js) into the 
command name and arguments.

#### Example commands:

No arguments:
```
test
```

A single required argument:
```
test <index>
```

A single optional argument:
```
test [index]
```

A single optional argument as a list:
```
test [indices...]
```

A required argument followed by an optional list:
```
test <index> [tags...]
```

An error will be displayed when a required argument is not supplied by the user.

**Note:** Since commander does not parse a quote-enclosed string as a single argument, any multi-word arguments will have to be given as a list argument (only one list argument can be used and it must be the last argument).

### description

This should be a short and concise description of the command and will be displayed with the list of commands in the `--help` usage information.

### action

This is the function that is called when the command is executed.  It will be given two arguments:

- **args** - an array of arguments passed to the command from the user

- **env** - the Commander environment, which contains additional command and argument information


## Optional Properties

Additional properties can be exported as well:

<table>
  <tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><strong>alias</strong></td>
    <td><em>string</em></td>
    <td>A single word that is used as an alias for the command</td>
  </tr>
  <tr>
    <td><strong>options</strong></td>
    <td><em>Object[]</em></td>
    <td>
      Provide one or more options that are only used by this command.  This property is an 
      Array of Objects with the following properties:
      <table>
        <tr>
          <th>Property</th>
          <th>Type</th>
          <th>Description</th>
        </tr>
        <tr>
          <td><strong>option</strong></td>
          <td><em>string</em></td>
          <td>The commander definition of the option.  For a flag option with no arguments: 
              <code>-f, --flag</code>.  For an option with an argument: 
              <code>-s, --start &lt;start&gt;</code></td>
        </tr>
        <tr>
          <td><strong>description</strong></td>
          <td><em>string</em></td>
          <td>The description of the option to be shown in the command help</td>
        </tr>
      </table>
      Options are accessible from the action function via the <code>env</code> object (as properties of <code>env</code> with the keys set to the long-name of the option).  Flag options will be set to <code>true</code> when provided and options with arguments will have the argument value set as the object property value.  Ex: <code>rtm test --flag --start mon</code> will have the properties set as: <code>env.flag = true</code> and <code>env.start = mon</code>
    </td>
  </tr>
  <tr>
    <td><strong>disableLogin</strong></td>
    <td><em>boolean</em></td>
    <td>Set this property to <code>true</code> to disable the automatic login check that is typically
    run before the start of each command.  Normally, if there is no stored user information the RTM login 
    procedure is started before a command is run.  This will disable that check.</td>
</table>
