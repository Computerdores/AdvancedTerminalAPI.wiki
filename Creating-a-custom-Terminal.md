All you really have to do to create a custom Terminal is to implement `ITerminal`. And register a method with the signature `ITerminal MyConstructor(InputFieldDriver driver)` via `AdvancedTerminalAPI.ReplaceITerminal`.

> [!NOTE]
> If you want to implement your own Terminal, please also look at [[Creating a custom Command|Creating-a-custom-Command]] for a better understanding how proper Terminals work.

# Creating a minimal Terminal
The following is an example of a minimal Terminal, which should serve as an overview of how an ITerminal implementation could work:
```cs
public class MinimalTerminal : ITerminal {
    private readonly InputFieldDriver _driver;

    private readonly Dictionary<string, ICommand> _commands = new();

    private ICommand _currentCommand;

    public MinimalTerminal(InputFieldDriver driver) {
        _driver = driver;
        _driver.OnSubmit += OnSubmit;
        _driver.OnEnterTerminal += OnEnterTerminal;
        // Add Vanillin Commands
        foreach (ICommand command in VanillinTerminal.GetBuiltinCommands(GetDriver())) {
            AddCommand(command);
        }
    }

    public InputFieldDriver GetDriver() => _driver;

    public void AddCommand(ICommand command) => _commands[command.GetName()] = command;

    public IEnumerable<ICommand> GetCommands(bool includeBuiltins) {
        return includeBuiltins ? _commands : _commands.Where(command => !VanillinTerminal.GetBuiltinCommands(GetDriver()).Contains(command));
    }


    private void OnSubmit(string text) {
        string input = text;
        if (_currentCommand == null) {
            string[] words = text.Split(' ');
            input = words.Length == 1 ? "" : words.Skip(1).Join(delimiter: " ");
            if (_commands.TryGetValue(words[0], out ICommand cmd))
                _currentCommand = cmd;
        }
        if (_currentCommand is {} command) {
            CommandResult result;
            result = command.Execute(input, this);
            _driver.DisplayText(result.success ? result.output : "Command didn't work\n", result.clearScreen);
            if (!result.wantsMoreInput) _currentCommand = null;
        } else if (text != "") {
            _driver.DisplayText("Command not found\n", true);
        }
    }

    private void OnEnterTerminal(bool firstTime) {
        _driver.DisplayText("Welcome!\n", true);
    }


}
```
To register this, you would simply call the following:
```cs
AdvancedTerminalAPI.ReplaceITerminal(d => new MinimalTerminal(d));
```
> [!NOTE]
> If you try to actually use this in the Game, you will quickly notice that the experience of using this is quite horrible. <br> For that reason, if you are looking for a Starting Point take a look at the `VanillinTerminal` instead.