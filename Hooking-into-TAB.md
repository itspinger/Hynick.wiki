# How to hook into TAB?
Hooking into TAB is pretty simple. Most of the job is already done by Hynick, which is changing the rank automatically. 
However, depending on your current configuration of TAB your tab name and nametag name might not get updated automatically, because they simply depend on another placeholder (by default it's an Essentials placeholder) which simply doesn't get updated on the player.

**To fix this, there are 3 steps you need to follow:**
1. Install the `Player` PAPI extension on your server by doing: `/papi ecloud download Player`. (you might be able to skip this step if you have another placeholder extension which returns the current name of the player which `%essentials_nickname%` doesn't do.
2. Go into TAB `config.yml` file and enable `unlimited-nametag-mode` (you can `CTRL + F` to find it faster since the config is quite messy)
3. Go into TAB `groups.yml` file and set `customtabname` and `customtagname` to: `"%player_name%"`

You can now refresh the TAB plugin by doing `/tab reload` and you're good to go!