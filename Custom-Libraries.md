# Custom Libraries in /lib/
## Information
/boot/load *executes* every file in /lib/ step by step.
This means that they don't get loaded up like os.loadAPI does load, but instead it just runs the file and the file has to do its stuff to handle _G variables.
This allows libraries to put specific variables/tables/values to a specific table in _G (not like os.loadAPI, which puts everything in _G.filename) and even just do something and don't put anything in _G.

## Usage
To make an own library, which should behave like an API, follow this example:
```lua
local table = {} --this table contains the functions of the API
table.printHello = function() --this function just simply prints "hello"
  print("Hello")
end

local function mySeperateFunction() --this function gets put seperately in _G, named "doSomething"
  print("Hello, this is func#2")
end

_putLib("myLibrary", table) --This puts the WHOLE table (called "table", contains "printHello") into _G.lib.myLibrary; that's why it's called "_putLib"

_put("doSomething", mySeperateFunction) --This puts the "mySeperateFunction"-function into _G.doSomething;

--This is now finished and you can call _G.lib.myLibrary.printHello (or without _G) and _G.doSomething (or without _G)
```