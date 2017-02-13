# Services (from shell.lua)
## Information
Services are located at the top most layer of coroutines the user can manipulate.
Services are basically programs that run at the same time, which can be useful for making custom Modem APIs for example or running servers in the background. (Services can STILL DRAW ON THE SCREEN however...)
Normal services get started up and then it tries to start the core service, if THAT fails, the whole system sets the STATE_DEAD flag to true, which leads to /vit/alive shutting the system down.

## Usage of the API (+ extra functions in the shell API)
There are some basic functions in lib.serv that allow you to control the service list, that gets loaded at boot. (Editing while running OS leads to having to reboot to apply the change)
```lua
lib.serv.set(name/path, bool/"core")
```
This sets a given service (located in /etc/services.d/) OR a program (full path) to the given value (either a boolean OR "core", which disables the old "core")

```lua
lib.serv.update()
```
This normally gets called automatically when updating something in the servicelist, but just in case:
It checks every entry in the list if the actual program exists (non-existend --> deleted) and then saved the list in /etc/services.conf

```lua
lib.serv.giveList()
```
This return a COPY of the list with all the set values.

```lua
shell.startServ(fullPath)
```
This basically runs a file as a service

```lua
shell.stopServ(fullPath)
```
This stops a service, which was instantiated with shell.startServ()