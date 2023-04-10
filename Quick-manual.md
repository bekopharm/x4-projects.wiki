Quick manual:

* Clone [this](https://github.com/bekopharm/x4-projects/tree/linux-compat) somewhere and symlink `game/extensions/sn_mod_support_apis` to the folder `sn_mod_support_apis` from the checkout (move an existing folder outside of extensions!)
* Install lua5.1-socket on your system (lua5.4-socket does NOT work)
* symlink `/lib64/lua/5.1/socket/*` to `game/ui/core/lualibs/` OR `game/extensions/sn_mod_support_apis/lua/c_library/socket/` - path depends on your system
* Start the game and go to Options Menu => Extension Options => Named Pipes API and enter the ABSOLUTE path to your savegame folder at "Pipe Prefix Linux". Mine is `/home/beko/.config/EgoSoft/X4/save` - ymmv.

That's it. Pipe servers should spawn on new/loaded games in that save folder, e.g.: `~/.config/EgoSoft/X4/save/x4_python_host.xml`

Why the save folder? It's the only folder I can unlink files from Lua. That's also why it needs the file ending ".xml" even when it's not an xml. It's a loophole in the DeleteSavegame() function. If you don't adjust this it will spawn in `/tmp` and has to be deleted manually after each tear-down!

For a quick test you can just tail the socket e.g. with netcat: `nc -U ~/.config/EgoSoft/X4/save/x4_python_host.xml` where new messages from extensions, like X4-External-App, should show up.

Most documentation so far is inline in `linpipe.lua`, on the todo list.