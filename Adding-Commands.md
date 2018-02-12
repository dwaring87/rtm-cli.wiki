# Adding Commands

All `rtm-cli` commands are automatically parsed from the files in the `/src/cmd/` directory in the source code.  Each JavaScript file is a Node module that corresponds to a single command and exports a number of properties that are used to build the command.

## Required Module Exports

At a minimum, the file must export the following properties:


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


## Optional Module Exports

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


## Helper Functions

The following modules located in the `/src/utils/` directory may be useful in the `action` function when executing the command:

- **config** - get the user configuration (the default configuration properties or those overridden by the user configuration file or a configuration file provided as a CLI option)
  - **config.client** - The RTM client information
  - **config.config** - The entire configuration
  - **config.get()** - get the entire configuration
  - **config.user(callback)** - get the logged in user, where callback is a function accepting an `RTMUser` instance as an argument
  - **config.reset(file)** - reset the RTM configuration with the specified user config file, where file is the file path
  - **config.read(file)** - read a configuration file to merge with the existing configuration, where file is the file path
  - **config.saveUser(user)** - save the RTM User to the user configuration file, where user is an RTMUser instance
  - **config.removeUser()** - remove the saved RTM User information from the user configuration file

- **filter** 
  - **filter(filter)** - add additional RTM filters to the preconfigured filter options, where filter is the additional filter text

- **finish**
  - **finish()** - use this function to finish the execution of a command.  It will exit the process if not in interactive mode or return to the interactive prompt if started in interactive mode.

- **log** - console printing functions
  - **log(text, newline=true)** - log the specified text to the console and optionally disable a newline at the end of the text
  - **log.info(text, newline=true)** - log the specified text styled as an info block and optionally disable a newline at the end of the text
  - **log.error(text)** - log an error message using the spinner fail function
  - **log.style(text, style=reset, newline=false)** - log the specified text using the specified chalk style attributes (ie bgYellow.black).  You must specify when to end the line by setting newline=true.
  - **log.spinner.start(text)** - start the spinner with the specified text
  - **log.spinner.stop()** - stop the spinner
  - **log.spinner.success(text)** - Set the spinner as a success with the specified text
  - **log.spinner.error(text)** - Set the spinner as a failure with the specified text

- **prompt** - console prompt function
  - **prompt(prompt..., callback)** - Prompt the user for a set of answers, where prompt is one or more questions to prompt the user with and callback is a callback function accepting a two-dimensional array of answers.  The prompt will keep looping through the questions until a blank line is entered by the user.

An example for the prompt function:
```javascript
const prompt = require('../utils/prompt.js');
prompt("Question 1:", "Question 2:", function(answers) {
  console.log(answers);
});
```
will have the following output:
```
[Enter a blank line when finished]
Question 1: Answer 1A
Question 2: Answer 2A
Question 1: Answer 1B
Question 2: Answer 2B
Question 1:
[ [ 'Answer 1A', 'Answer 2A' ], [ 'Answer 1B', 'Answer 2B' ] ]
```
