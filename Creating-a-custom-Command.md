To implement a custom command you need to create a new Class which implements `ICommand`

# Creating a simple command
First lets layout the skeleton of what our class is going to look like:
```cs
public class TNCCommand : ICommand {
    public string GetName() {
        throw new System.NotImplementedException();
    }

    public CommandResult Execute(string input, ITerminal terminal) {
        throw new System.NotImplementedException();
    }
    
    public ICommand CloneStateless() {
        throw new System.NotImplementedException();
    }
}
```
Now lets look at my Implementations for these methods.

## `GetName`
I want this command to be called using `tnc` so I will implement the method as follows:
```cs
public string GetName() => "tnc";
```
> [!NOTE]
> If you don't return a hardcoded value, I wouldn't recommend having this value change after the Constructor finishes, because that will most likely lead to Player confusion.

## `Execute`
Execute is relatively simple to implement, you do what ever your command should do and return Information about what the output should look like (e.g. what should the output of the command be, should previous output be cleared, etc.).
Let's take a look at my implementation:
```cs
public CommandResult Execute(string input, ITerminal terminal) {
    return input.ToLower() switch {
        "yes" => new CommandResult("Thank you for agreeing to the Terms & Conditions!"),
        "no" => new CommandResult("Error: User did not agree to the Terms & Conditions!", success: false),
        _ => new CommandResult(output: "Please agree to the Terms & Conditions by typing 'yes'\n",
            clearScreen: false, wantsMoreInput: true)
    };
}
```
If you try this out you will see that no matter what you enter the command will only "terminate" once you enter 'yes'. So as you can see we can not only tell the `ITerminal` what to output, whether there was an error or whether to clear the previous text, we can also ask for more input.

Another way to achieve similar behaviour would as follows:
```cs
private bool _firstExecution = true;

public CommandResult Execute(string input, ITerminal terminal) {
    if (!_firstExecution)
        return input.ToLower() switch {
            "yes" => new CommandResult("Thank you for agreeing to the Terms & Conditions!"),
            "no" => CommandResult.GENERIC_ERROR,
            _ => CommandResult.IGNORE_INPUT
        };
    _firstExecution = false;
    return new CommandResult(
        output: "Please agree to the Terms & Conditions by typing 'yes'\n",
        wantsMoreInput: true
    );
}
```
Here we use the predefined `CommandResult.GENERIC_ERROR` to display a generic error message and `CommandResult.IGNORE_INPUT` to wait for the next input without changing what is being displayed (expect clearing the Players input).

## `CloneStateless`
This Method is relatively simple to implement and is used by `ITerminal`s to create a new instance of the command before or after it was executed. That means that Configuration Information that changes how the command works should be copied to the new instance, while information pertaining to the execution state (e.g. the private `_firstExecution` variable from the previous example) should not.
My implementation for this example:
```cs
public ICommand CloneStateless() => new TNCCommand();
```

## Complete Class
The complete class using the second implementation of Execute looks like this:
```cs
public class TNCCommand : ICommand {
    public string GetName() => "string";

    private bool _firstExecution = true;
    public CommandResult Execute(string input, ITerminal terminal) {
        if (!_firstExecution)
            return input.ToLower() switch {
                "yes" => new CommandResult("Thank you for agreeing to the Terms & Conditions!"),
                "no" => CommandResult.GENERIC_ERROR,
                _ => CommandResult.IGNORE_INPUT
            };
        _firstExecution = false;
        return new CommandResult(
            output: "Please agree to the Terms & Conditions by typing 'yes'\n",
            wantsMoreInput: true
        );
    }

    public ICommand CloneStateless() => new TNCCommand();
}
```

# Optional Interfaces
If you want to enhance the experience of using your command, you can also implement optional Interfaces like `IDescribable` or `IPredictable`:
- `IDescribable`: This lets Terminals that support it automatically add your command to their Help menu according to the Information provided via the interface.
- `IPredictable`: Terminals that support auto completion will use the this to let your command determine how the arguments for it should be auto completed.
- `IAliasable`: Terminals will, when adding your command, also add the Commands provided via the interface.