# Quick install manual for X4 8.x:

**Do not use symlinks. That is no longer accepted by X4 since version 7.x**

* Clone [this](https://github.com/bekopharm/x4-projects/tree/linux-compat) somewhere and COPY `extensions/sn_mod_support_apis` from the checkout to the to the `extensions` folder of X4 (move an existing `sn_mod_support_apis` folder outside of extensions! Beware that Steam may overwrite this when you subscribed to the same mod on Steam!).
* Install `lua5.1-socket` on your system (`lua5.4-socket` does **NOT work**)
* Copy `/lib64/lua/5.1/socket/*` to `game/ui/core/lualibs/` OR `game/extensions/sn_mod_support_apis/ui/c_library/socket/` - path depends on your system
* Launch X4
  * => Settings
    * => Extensions
      * => Set `Protective UI Mode` to **OFF**
* Start/load a game (mods will not be loaded before)
* Open Option menu (ESC)
  * => Extensions Options
    * => Named Pipes API
      * => Pipe Prefix Linux
        * => Note down _absolute_ path to savegame folder

That's it. Pipe servers should spawn on new/loaded games in that save folder, e.g.: `~/.config/EgoSoft/X4/save/x4_python_host.xml` - use this for your external companion apps. How you point any external app to the socket is out of scope and may need additional tweaks in the app.

Why the save folder? It's the only folder I can unlink files from Lua. That's also why it needs the file ending ".xml" even when it's not an xml. It's a loophole in the DeleteSavegame() function. In any other folder you'd have be deleted the sockets manually after each tear-down!

For a quick test you can just tail the socket e.g. with netcat: `nc -U ~/.config/EgoSoft/X4/save/x4_external_game.xml` where new messages from extensions, like [X4-External-App](https://www.nexusmods.com/x4foundations/mods/818), should show up.

Most documentation so far is inline in `linpipe.lua` and `linux_pipe.lua`, further documentation is on the todo list.

# Debug

X4 has various command line parameters. Keep in mind that the sockets are spawned _on load_ so there won't be much to see from the game main menu. To get a full debug log run it like this:

## Steam

> %command% -debug all -logfile debuglog.txt

## GOG

From within the folder `X4_Foundations/game` run:

> ./X4 -debug all -logfile debuglog.txt

A log file will be created next to _your_ save folder.

## Logfile

This is an example how to tail said log and limit it somewhat to get only Linux_Pipe related output:

> tail -f ~/.config/EgoSoft/X4/6336528/debuglog.txt | grep Lin

A successful log might look like this:

```txt
[=ERROR=] 21530.78 Looks like Linux, loading linpipe
[=ERROR=] 21531.00 [LinPipe] looking for socket lib in the following paths: extensions/sn_mod_support_apis/ui/c_library/?.so;?.so;ui/core/lualibs/?.so
[=ERROR=] 21531.00 [LinPipe] socket/core.so was loaded
[=ERROR=] 21531.00 [LinPipe]: LuaSocket 3.0.0 found, debug support is disabled
[=ERROR=] 21531.00 [LinPipe] socket/unix.so was loaded
[=ERROR=] 21531.00 [LinPipe]: Preparing new socket x4simpit
[=ERROR=] 21531.00 [LinPipe]: Lingering sockets in savegame folder are deleted automatically
[=ERROR=] 21531.00 [LinPipe]: Creating new socket server at /home/beko/.config/EgoSoft/X4/save/x4simpit.xml
[=ERROR=] 21531.00 [LinPipe]: Struct ready x4simpit
[=ERROR=] 21531.00 [LinPipe]: Returning pipe x4simpit
[=ERROR=] 21531.00 [LinPipe] looking for socket lib in the following paths: extensions/sn_mod_support_apis/ui/c_library/?.so;?.so;ui/core/lualibs/?.so
[=ERROR=] 21531.00 [LinPipe] socket/core.so was loaded
[=ERROR=] 21531.00 [LinPipe]: LuaSocket 3.0.0 found, debug support is disabled
[=ERROR=] 21531.00 [LinPipe] socket/unix.so was loaded
[=ERROR=] 21531.00 [LinPipe]: Preparing new socket x4_python_host
[=ERROR=] 21531.00 [LinPipe]: Lingering sockets in savegame folder are deleted automatically
[=ERROR=] 21531.00 [LinPipe]: Creating new socket server at /home/beko/.config/EgoSoft/X4/save/x4_python_host.xml
[=ERROR=] 21531.00 [LinPipe]: Struct ready x4_python_host
[=ERROR=] 21531.00 [LinPipe]: Returning pipe x4_python_host
[=ERROR=] 21531.10 [Linux_Pipe][x4_python_host] Preparing new coroutine for server x4_python_host
[=ERROR=] 21531.10 [Linux_Pipe][x4simpit] Preparing new coroutine for server x4simpit
[=ERROR=] 21531.25 [Linux_Pipe][x4_python_host] New connection unixstream{client}: 0x7fa827e7e040 for x4simpit
[=ERROR=] 21531.25 [Linux_Pipe][x4_python_host] Accepted new connection unixstream{client}: 0x7fa827e7e040
[=ERROR=] 21531.27 [Linux_Pipe][x4simpit] Writing to client unixstream{client}: 0x7fa827e7e040
[=ERROR=] 22431.98 [Linux_Pipe][x4simpit] Wrote 398 characters to client unixstream{client}: 0x7fa827e7e040
[=ERROR=] 22431.98 [Linux_Pipe][x4_external_game] [GC] Removing server socket coroutine
[=ERROR=] 22431.98 [Linux_Pipe][x4_external_game] [GC] Deleted socket x4_external_game
[=ERROR=] 22431.98 [Linux_Pipe][x4_python_host] [GC] Removing server socket coroutine
[=ERROR=] 22431.98 [Linux_Pipe][x4_python_host] [GC] Deleted socket x4_python_host
[=ERROR=] 22431.98 [Linux_Pipe][x4simpit] [GC] Removing server socket coroutine
[=ERROR=] 22431.98 [Linux_Pipe][x4simpit] [GC] Deleted socket x4simpit
```