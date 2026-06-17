# Prelude
There's quite a few traps that you may encounter while making an addon collection. From Vortex, though Skyrim itself, to the average user's poor reading skills.

This list is not exhaustive and non-addon issues may be described as well.

If you have any experience with collection foot-guns not mentioned here, feel free to open an issue.
# File Conflicts
A common issue with a lot of collections is that they generate conflicts with base GTS. This occurs because Vortex cannot ship rules for mods that are not in a collection.

There are 3 ways of getting around the issue.
## Dependency Injection
Ship both sides of the conflict. This is the most reliable, but it requires a lot of effort over time and active maintenance. This way will often lock the addon to a specific GTS version, and installing on an incorrect version will result in a lot of issues. In CE, this is called Dependency Injection. 

Due to the relatively high maintenance burden, this option is discouraged.

## Using Optional Mods
Add the conflicting base GTS files as optional mods. This is theoretically the best way, as Vortex will resolve rules properly and default to a conflict in case the mod has updated, but in practice it falls short. CE, like GTS, uses optional mods for AE Upgrade support and cannot use this method. Also any users erroneously installing the optional mods will cause issues.

There may also be issues on a GTS update where the old mods stick and cause conflicts. The best way to for users to update GTS with a collection that uses this method, is to uninstall it, update GTS, then install it again.

## Resolving Manually
On your collection page, add a list of all conflicts your addon causes, and how they should be resolved. This way requires the least maintenance and can make your addon last a while between updates. The downside is that the installation becomes a bit more involved on the user's part.

If you wish to see what conflicts your addon causes, clear all mod rules, apply GTS rules, apply your addon's rules, and you should be left with conflicts between GTS and your addon. This is what users will have to resolve on their own.

This is the preferred way of handling conflicts, as it's dramatically less likely that a GTS update will break it, unlike the two solutions above.

## Hybrid
Probably the best way for most collection is to do a mix of Dependency Injection and manual resolution. Certain mods in GTS extremely unlikely to update, and therefore are prime candidates for Injection. Any mods that are often update, like GTS - Specific Patches or similar, are better left with manual resolution instructions.

# Bad Plugin Groups
Certain addons contain a set of tangled up plugin groups which often cause issues and cycles. To check if you're affected, go into the plugins tab and click manage groups on the toolbar. The groups should go in a straight line, like so:
<img width="914" height="467" alt="Clean Plugins" src="https://github.com/user-attachments/assets/85cb4859-1d3f-4e59-bdc0-7dd16ec2f324"/>
If your plugins do not look like this, then you need to clean them.

To clean up your plugin groups do the following:
1. Disable all addons in the mods tab
2. Open the plugin group management
3. Right-click the empty space and select reset
4. Follow this on the GTS wiki to order GTS' plugins properly https://gatetosovngarde.wiki.gg/wiki/Resolving_Cycles
5. Re-enable your addons
6. Re-export your addon collection to NM

This one is quite bad since it spreads. If you download a collection with bad groups, your collections will also have them unless you remove them yourself.

# Plugin Conflicts
By 'plugin conflicts' I mean any of your mods conflicting with GTS ones by overriding the same record in a plugin. Typically, this is resolved via plugin rules or groups. However, this has the same problem as files, rules cannot be created for plugins that are not in a collection. On top of that, rules or plugin groups can be quite unreliable, therefore the best way to resolve these conflicts is by forwarding select records in a custom patch.

This requires fairly basic understanding of xEdit and is a good way to learn it. Any time you're adding a plugin, inspect it for conflicts with GTS, and add any conflicting records to your custom patch. Make sure to add any plugins participating in the conflict as masters of the patch, so that it will always load after all of them.

# Mod Versioning
Vortex allows you to set 3 different version settings for mods. 'Prefer Exact', 'Newest' and 'Exact Only'. You should only ever use Exact Only, in newer versions of Vortex, it is the default. If you're on an older version , you'll need to change it from Prefer Exact to Exact Only.

Prefer Exact and Newest can break if those mods get updated, especially if their FOMOD installer changes. Prefer Exact behaves like Newest 90% of the time. It's intended for small collections where mod updates are unlikely to break things. Newest is intended for mods that do not have any compatibility issues or ones you control yourself.

Before exporting your collection, CTRL + A and set all mod versions to Exact Only, just to be sure.

# Mod Configuration Menu
If you wish to adjust settings in the MCM, you should use the MCM Recorder. GTS has a recording and adding one is simple. If your recording runs after GTS', it will override any GTS settings. The order in which recordings run is alphabetical, so if yours is running before GTS', add a 'z' at the start of it's name.

Sometimes, while creating a recording, the Recorder will complain about an unknown option. This means the menu is generated with MCM Helper and you should adjust the mod's ini file instead.

GTS includes MCM Unlocked which bypasses the default 128 MCM limit.

# Modifying GTS Plugins
Changing any GTS-specific plugins (such as GTS Patches - Quests.esp) is generally a very bad idea. Note that this refers to modifying or replacing the plugin file, not making a patch. This can cause all kinds of issues, silent corruption or untraceable CTDs if GTS updates the plugin.

Stubbing plugins, i.e. replacing them with an empty one, is safe if no other plugin depends on the stubbed plugin. If the plugin is safe to remove, it's safe to stub. Stubbing a plugin generally requires a new save file.
# SkyPatcher
By default, GTS disables most features of SkyPatcher. If every collection shipped it's own SkyPatcher config to undo this, it would cause a lot of conflicts.

For this reason, if you need SkyPatcher, please use the GTS Addon Common Resource file from [here.](https://www.nexusmods.com/skyrimspecialedition/mods/158815)
# Naming
You should avoid special characters in the name of your collection. Specifically, characters that are disallowed in file names on Windows, such as `:`, `?`, `"`

While Vortex should strip away these characters before making any temporary files with your addon's name, it can fail to do that.