## Limitations
All reads and writes to the game performs network operations. Keep in mind how often you make network requests, because it can highly impact the performance of your automations. The game itself will normally not slow down no matter how many operations you make, but each network operation blocks your code until the operation is done and usually takes about 0.5ms to 2ms. In practice, this means there's a limit to how many memory operations you can make in 1 tick cycle (16ms). 
> If your `OnTick`-function takes more than 16ms to run, all subsequent calls to the tick-function will be skipped. However, the `ticks`-argument is always incremented by 1, even if the call to it is skipped.  

## Using Ratchetron to read and write memory
Ratchetron is the API we use to perform memory operations on the PS3 in RaCMAN. It's a C# class exposed to Lua and can be used in Lua without much fuss. 

### Reading memory
```lua
Ratchetron::ReadMemory(process_id, address, size)
```
You can get the process ID of the currently running game by using the globally exposed variable `GAME_PID`. For `address` and `size` you specify the address of where to read and the amount of bytes to read, respectively. 

### Writing memory
```lua
Ratchetron::WriteMemory(process_id, address, size, bytes)
```
Writing memory is similar to reading memory in the first 3 arguments. The last argument takes a C# byte array, you can turn a Lua `table` into a C# byte array by using the function `ba(lua_table)`.

### Making the data useful
C# byte arrays aren't super useful to work with in Lua so there are a couple of helpful conversion functions exposed to Lua you can use to convert byte arrays to useful data types.  
`bytestoint(bytes)` – Converts C# byte array to a number.  
`bytestofloat(bytes)` – Converts C# byte array to a floating point number.  
`inttobytes(number, size)` – Converts a number to a C# byte array with the given size.  
`floattobytes(number)` – Converts a floating point number to a 4-length C# byte array. 

## Endianness
The PS3 uses big-endian and that's what's returned with the Ratchetron APIs, but if you use the convenience conversion functions you shouldn't need to think about it.  