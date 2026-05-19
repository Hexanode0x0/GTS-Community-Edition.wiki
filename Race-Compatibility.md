# Overview
A good few things traditionally break with adding custom races. [Race Compatibility SKSE (RCS)](https://www.nexusmods.com/skyrimspecialedition/mods/122592) takes care of a lot of this conflict area by allowing custom races to have 'proxy races'. These proxy races are used for condition checks. For example, if you have a half-khajiit race and define khajiit as a proxy, you'll get all the khajiit dialogue options, and the game will generally see you as a khajiit.

RCS automatically takes care of engine conditions, but not scripts. All scripts that check and modify the player's race need to be patched. Fortunately, these are few and far between. Most mod authors also provide soft comparability in the form of some kind of fallback for a custom race.

There are a few outliers that CE patches to work with RCS:
- At Your Own Pace - Companions (CompanionsHousekeepingScript)
- Undeath (NecroLichTrackingQuest)
- Vampirism (PlayerVampireQuestScript)

This does not mean that all custom races are fully compatible, each will still need an esp patch.

### **DO NOT USE THE ORIGINAL RACE COMPATIBILITY MOD. ONLY USE RCS.**

If you need RaceCompatibility.esm, use the one from RCS' patch hub. Do not install any other patch, CE covers the scripts.

# Patching Notes
Proxy races should be defined per RCS.

Custom races should conform to [Aetherius](https://www.nexusmods.com/skyrimspecialedition/mods/26686), which is GTS' race overhaul.

Any custom race should be assigned the right skeleton, probably of their closest proxy. This is from [FK's Diverse Racial Skeletons.](https://www.nexusmods.com/skyrimspecialedition/mods/38563)

Snow Elves that use the vanilla race need to have the playable flag added, as it's removed by GTS' Synthesis patch.

Elvish races should be added to the DRBL_ElfRaceList formlist to receive an Elf lich model.

Orcish races should be added to the DRBL_OrcRaceList formlist to receive an Orc lich model.

Khajiiti races should be added to the DRBL_KhajiitRaceList formlist to receive a Khajiit lich model.

Argonian should be added to the DRBL_ArgonianRaceList formlist to receive an Argonian lich model.

Do not add your race to any of these formlists to have it appear human.

Note that this is about skeletons and bone structure. A half-khajiit should receive an Elven or Human appearance.