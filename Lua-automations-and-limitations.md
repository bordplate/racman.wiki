## What is Lua?
[Lua](https://www.lua.org) is a light-weight scripting language. It does not need to be compiled and has support for common concepts, like object-orientation.  

You can get an introduction to Lua from the [official Lua resources](https://www.lua.org/manual/5.3/).

## Automation vs mod
We call the scripting capabilities in RaCMAN "automations" because the code is never injected into the system. Instead, what happens when you read or write a value is that a network request is performed to the PS3 to read/write the respective memory. This gives you access to write to any part of the game, even parts of memory that is write-protected to the game itself (like all executable memory in PS3 games).  

## Limitations
Because all reads and writes use network requests, there are some limitations to what's possible in the game. Perfomance of each operation is extremely dependant on the setup of the automation's user. On a good connection, operations typically take between 0.5ms and 2ms, but a bad connection can take a lot longer, there is no upper bounds on a truly terrible connection.  