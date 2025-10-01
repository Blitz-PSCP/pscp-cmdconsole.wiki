Custom Commands work the same way as the default commands. They provide a way for developers to add debug/moderation commands for their server.

By default, the provided commands script has setup most of the stuff for you alongside a few minor commands for the console itself. However, it is still important to understand why things are done the way they are.

# Clearing Old Commands
The `CommandService.CleanCommands()` removes all commands in the list. You should place it before all your commands. This allows you to simply rerun the script instead of doing a full restart of the command service or server.

# Making a Command
Creating a Custom Command is as simple as calling `CommandService.AddCommand(CommandInfo: CommandInfo)`.

## The Command Info Struct
The command info type is a table of data that is passed as the only argument for `CommandService.AddCommand(CommandInfo: CommandInfo)`. It is also in the `CommandContext` and returned from the `CommandService.GetCommand(CommandInput: String)`. The structure of the table looks something like this:
```js
{
  Name = "example", // The name of the command. Will also be used to execute the command with.
  Level = 0, // The minimum permission level requirement for this command.
  Aliases = {"example2", "example3"}, // Optional. Other strings the command can be executed with.
  ArgInfo = "<target>", // Optional. Used in help to tell the user what to input and does nothing else.
  Description = "An example command." // Optional. A small description that tells the user what the command is about.

  Execute = function(Context, Args) { // A function that will run when the command is executed. The context is a CommandContext. Args is a string array.
    return "Hello World." // Anything returned by this command will logged. The same as saying Context:Log("Hello World")
  }
}
```

## The Command Context Struct
This is the first argument in the execute command. It is an struct that contains, well, context about how the command was executed.

Properties:
* Executor - The player who executed the command.
* Command - The CommandInfo struct passed into the AddCommand function.
* CommandInput - The string that was used to run the command.

Methods:
* Send(Text: string) - Sends a message as a log to the console
* Error(Text: string) - Sends a message as an error to the console.