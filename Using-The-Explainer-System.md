# General
The explainer system is fairly robust and easy to integrate with. You only need fairy basic scripting knowledge to send and display them. CE handles a lot of the hard logic and checks. The only thing you are responsible for is sending and receiving your explainer.

This logic can be a part of your mod without strictly requiring CE. If CE is not there, the explainer callback will simply never arrive. You just need to make sure that your code handles that case properly, which itself is not hard.
# How It Works
The code for this is located in CE_Explainer_Controller.psc in the main patch, and in CE_Explainer_Watcher.psc, also in the main patch. Feel free to reference or copy parts of it.

When you want to show an explainer, you need to send the 'CE_Explainer' [modevent](https://ck.uesp.net/wiki/ModEvent_Script). The modevent needs to have a single string as it's payload, this string will identify your explainer and also be shown to the user. If you send the string "Special Sword", then that will be what the player sees.

Once you send an explainer, you'll receive a 'CE_Explainer_Callback' modevent with two parameters, a string and a bool. The string will be the same as what you sent, so make sure to check it, otherwise your code will trigger on explainers that are not yours. The bool is true if the player has accepted the event, and false if it timed out.

The explainer you sent will be shown to the player under the following conditions:
* Movement controls are enabled
* Activation controls are enabled
* Looking controls are enabled
* The game is not in menu mode
* The player is not in combat
* The player is not using furniture or in furniture animation

If any of these are are false, the explainer will be queued. If any of these become false while an explainer prompt is being shown, the prompt will be hidden until it's okay to show it again.

When multiple explainers want to show themselves at the same time, they will be queued. The queue has 50 spaces, and if it's full, no new explainers will be added and a warning notification will be shown.

# How To Add Your Own
Your code should do the following:
1. Listen for an event that will trigger the explainer
2. Check the CE_BlockExplainers global value
3. Check if your explainer has already been sent
4. Check if the event is what you want
5. Send the explainer modevent
6. Listen for a callback
7. Check if the explainer is yours
8. Check if the player accepted it
9. Show your message boxes or whatever else

Let's now create a few snippets that do all those steps by themselves, and assemble them into a full explainer script. It will listen for when the player crafts a special sword, and send an explainer for it.

## Listening for events
Typically, you'll want to have a quest with a player alias, then attach a [script to that alias](https://ck.uesp.net/wiki/ReferenceAlias_Script). This will enable you to listen for most events the game has. This is where you should put most of your logic, but you don't necessarily have to.

If you want to check engine conditions, you can give the alias spells with conditioned magic effects, then use [`OnEffectStart`](https://ck.uesp.net/wiki/ActiveMagicEffect_Script) to talk with your alias script or send explainers when the conditions pass.

While the game does provide a good amount of events you can listen to, PO3's [Papyrus Extender](https://github.com/powerof3/PapyrusExtenderSSE/wiki) has a lot of very useful events.

An example of listening for a Papyrus Extender event:
```
import PO3_Events_Alias

Event OnInit()
    RegisterForItemCrafted(self)
EndEvent

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    {Your Explainer Code Here}
EndEvent
```
## Checking The Global
You can use the global as a standard property, however that will introduce a hard CE requirement. This global is set to 1 if explainer should **not** appear.

```
GlobalVariable Property CE_BlockExplainers Auto

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    if CE_BlockExplainers.GetValue() == 0
        {Your Explainer Code Here}
    endif
EndEvent
```

If you want to still check it, but not have that hard dependency, you can do the following:

```
GlobalVariable CE_BlockExplainers

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    CE_BlockExplainers = Game.GetFormFromFile(0x0000091E, "GTS CE - Easy Mode.esp") as GlobalVariable
    if CE_BlockExplainers == None || CE_BlockExplainers.GetValue() == 0
        {Your Explainer Code Here}
    endif
EndEvent
```
## Check If It's Already Been Sent
You can keep a simple boolean to remember if you sent an explainer.
```
bool hasExplainerBeenSent

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    if !hasExplainerBeenSent
        {Your Explainer Code Here}
        hasExplainerBeenSent = true
    endif
EndEvent
```
## Check If The Event Is What You Want
Typically, you'll get some broad event, like the item crafted one, so you'll have to run some checks to ensure you're sending your explainer at the right time. Here we only care about if the player crafts the sword.
```
Weapon Property SpecialSword Auto

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    if craftedItem == SpecialSword
        {Your Explainer Code Here}
    endif
EndEvent
```

## Send The Modevent
This is quite simple. You should read the modevent documentation, linked at the top.
```
Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    {Previous Checks Here}
    int handle = ModEvent.Create("CE_Explainer")
    ModEvent.PushString(handle, "Special Sword")
    ModEvent.Send(handle)
EndEvent
```

## Listen For Callback
This is almost the same as a regular event. The event parameters, a string and a bool, must be present and in that order.
```
Event OnInit()
    RegisterForModEvent("CE_Explainer_Callback", "OnExplainerCallback")
EndEvent

Event OnExplainerCallback(string explainerName, bool accepted)
    {Show Explainer Code Here}
EndEvent
```
## Check If The Explainer Is Yours
Do you remember how we sent an event with the "Special Sword" string? This string is how you identify your explainer callback from others.
```
Event OnExplainerCallback(string explainerName, bool accepted)
    if explainerName == "Special Sword"
        {Show Explainer Code Here}
    endif
EndEvent
```
## Check If The Player Accepted
Pretty much the same check, but for the other event parameter. `accepted` is already a boolean, so we don't need to run any comparisons.
```
Event OnExplainerCallback(string explainerName, bool accepted)
    if accepted
        {Show Explainer Code Here}
    endif
EndEvent
```
## Show Messages
How exactly you do this is up to you. CE uses message boxes so that's what I'd encourage you to do. If you want to do something else, like spawn an NPC to talk or whatever, you're welcome to.

CE uses arrays of messages (object) to easily show parts of the explainers in a sequence. This is done with a simple function you can just copy from here.

```
Event OnExplainerCallback(string explainerName, bool accepted)
    {Check Code Here}
    ShowExplainer(SpecialSwordExplainer)
EndEvent

Function ShowExplainer(Message[] explainerArray)
    bool exit = false
    int currentPage = 0
    while !exit
        int selected = explainerArray[currentPage].Show()
        if selected == 0
            currentPage = currentPage - 1
        elseif selected == 1
            exit = true
        elseif selected == 2
            currentPage = currentPage + 1
        endif
    endWhile
EndFunction
```
This `ShowExplainer` helper function has a few assumptions. Your boxes have exactly 3 buttons, 'Previous', 'Exit', 'Next', in that order.

The first message should have an impossible condition on it's 'Previous' button, since there is nothing before it. CE uses `GetWantBlocking == 20`.

Same with the last message, except the impossible condition should be on the 'Next' button, since there is nothing after it.

IF you have a single message, both 'Previous' and 'Next' should have the impossible condition.

## Putting It All Together
Our final script, with all the events and checks, (and some bonus stuff) should look something like this:

(You might find this easier to read when you copy it into some text editor.)
```
Scriptname ExampleExplainer Extends ReferenceAlias

import PO3_Events_Alias ; <- So we can use Papyrus Extender's OnItemCrafted() event.

GlobalVariable Property CE_BlockExplainers Auto ; <- Declare the explainer blocker global. I personally like all my properties and global values at the top.

Weapon Property SpecialSword Auto ; <- The sword we want to check for when crafting.

Message[] Property SpecialSwordExplainer Auto ; <- An array of messages that we want to eventually display.

bool specialSwordExplainerSent ; <- Keep track if we sent the explainer already.

Event OnInit() ; <- Called when the script is initialized and all properties are accessible. Skyrim's setup function.

    RegisterForModEvent("CE_Explainer_Callback", "OnExplainerCallback") ; <- Register for CE's callback.

    RegisterForItemCrafted(self) ; <- An event from Papyrus Extender.
EndEvent

Event OnItemCrafted(ObjectReference crafter, Location craftingLocation, Form craftedItem)
    if CE_BlockExplainers.GetValue() == 1
        return ; <- Check the value and return early if explainers should not be shown. Doing it like is means you don't have to check it if you have multiple explainers fire from the same event.
    endif
    
    if !specialSwordExplainerSent && craftedItem == SpecialSword ; <- Check if we have already sent the explainer, and if the crafted item is the one we care about.
        int handle = ModEvent.Create("CE_Explainer")
        ModEvent.PushString(handle, "Special Sword")
        ModEvent.Send(handle)
        specialSwordExplainerSent = true ; <- Set so we know we sent the explainer, and we won't send it again if the player crafts the special sword a second time.
    endif

    if specialSwordExplainerSent
        UnregisterForItemCrafted(self) ; <- Bonus points. Unregister for the event if we sent all the explainers we need from it. You don't have to do this, but it technically does save on performance.
    endif
EndEvent

Event OnExplainerCallback(string explainerName, bool accepted)
    if !accepted
        return ; <- Same principle as above. We don't do anything special when the player doesn't accept, so it saves on running a bunch of checks if you have a lot of explainers.
    endif

    if explainerName == "Special Sword"
        ShowExplainer(SpecialSwordExplainer) ; <- Show the actual explainer message boxes.
    endif
EndEvent

Function ShowExplainer(Message[] explainerArray) ; <- Helper function.
    bool exit = false
    int currentPage = 0
    while !exit
	int selected = explainerArray[currentPage].Show()
	if selected == 0
	    currentPage = currentPage - 1
	elseif selected == 1
	    exit = true
	elseif selected == 2
	    currentPage = currentPage + 1
	endif
    endWhile
EndFunction
```

And that's it. You compile the script, fill all properties, and it should work.