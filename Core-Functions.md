# System Functions
## Flag control
This function sets a flag to the specified value (you also can make your own with that..... but why? :P)
```lua
_flag([string], [bool/string/number])
```
### Example:
```lua
_flag("STATE_DEAD", true)
--this leads to /vit/alive shutting the system down
```

### Built-In flags:
1. STATE_DEAD = true/false : Is used by /vit/alive to check when to force-shutdown
2. STATE_CRASHED = [errormessage] : Is used by /vit/alive to display a blue-screen with the given message and then force-shutdown
3. STATE_SHUTDOWN = true/false : Is used by /vit/alive to check when to force-shutdown (The same as STATE_DEAD but isn't called by cLinux on unusual crashes)
4. text = true/false : Is used by /sys/shell.lua to check if it should ignore your services.conf or not (if true -> ignore -> starts up the commandline)

## Error printing
There are 2 functions used for error-printing.
```lua
printError(string) --the same as in CraftOS

cLinuxPrintError(string_source, string_message)
```

printError simply just prints a message in red textcolor... That's it.
cLinuxPrintError however prints out the first string inside []-brackets (used by the commandline for example to show you which program/task caused the error) and the second string for the actual error message.

## Global value control

There are 2 functions used to put tables/variables into _G, which are basically shortcuts for _G[blah] = meh
```lua
_put([string], [bool/string/number/table]) --puts the value directly in _G.string

_putLib([string], [bool/string/number/table]) --puts the value in _G.lib.string
```

