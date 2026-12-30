# What's New in AruaManager

Written for players — what changed and what it means for you, not how it was built.

> **Adding an entry?** Keep it plain. Say what you can now do, or what stopped going
> wrong. No file names, no class names, no packet opcodes. If a line only makes sense
> to someone who has read the code, rewrite it or leave it out.

---

## 3.7.1

**Storage Viewer shows the right items again**
After a recent game update, Storage Viewer showed wrong items and huge quantities. It now reads your
storage correctly. Anything saved since the game update may still look wrong, so open storage once on
each character to refresh it.

**Two more item names**
Boosted Muse Bonnet and Karkian Coin now show by name instead of a number.

---

## 3.7.0

**Tag your accounts**
Edit an account and pick its tags under Description. PVE, PVP, RB and Pilot are there to start with, and
you can add your own or right-click one to delete it. An account can have as many as you like.

**Find accounts by tag**
Click in Search on the Accounts tab to see your tags, then click one to show only those accounts. Click
more to narrow it down, like PVP and Pilot together. Typing a tag's name works too, and in New UI you can
click the tags on an account's row.

**See tags at a glance**
In New UI, tags show in their own column. If you don't use them, untick Show tags in the ••• menu.

---

## 3.6.0

**A new look for Accounts**
Click New UI at the top of the Accounts tab to see your accounts grouped by class. Fold away the
classes you don't need, and drag them into the order you like. Click New UI again to go back to the
original list. The app remembers how you left it.

**Class, level, Karkia level and SoulBound for each character**
Edit an account to set them. Class replaces the old note box. Karkia level goes from 0 to 40 and
unlocks at level 228, and shows next to the level, like 228(40).

**Sort accounts your way**
In New UI, each class is sorted by level, highest first, with your favourites on top. Click Level to
reverse it, or drag an account onto another to set your own order.

**Show only what you need**
The new ••• menu can hide the level, account name, alias or AruaGuard button for a slimmer list, hide
Visitors and characters with no class, and hide SoulBound characters or show only those.

**Make a party by dragging**
Drag characters into the box at the bottom of Accounts, give the party a name and save it. A link then
takes you straight to setting its location, resolution and position.

**A new look for Parties too**
New UI on the Parties tab shows each party as a card you can fold away or drag into order. Its •••
menu shows or hides each member's account name, location, window size and position.

**No need to retype your password**
When you edit an account, leave the password blank to keep the one you already saved.

**More of the app in Spanish**
Everything new here is available in Spanish, along with several Options settings that were still in
English.

**Changes are saved straight away**
Adding, editing, moving or deleting accounts and parties is now saved at once, not only when you close
AruaManager. If you had two copies open, closing the older one could undo your changes; it no longer
does. Accounts and parties restored from a backup are no longer overwritten as the app closes either.

**Tidier Options**
Default server, Show logins and Move logins now have their own section at the top, and Streamer Mode
has its own section too.

---

## 3.5.1

**Theme Editor: "Fix window colours" works on a fresh install**
On an install where the game keeps its window files packed away (a new install, before you've opened
them), "Fix window colours" failed with "No such file" for windows like Clan, Community, the crafting
windows and Fuse. It now writes the fixed versions straight into the game's UI folder for you, so the
fix applies whether or not those files were already unpacked.

---

## 3.5.0

**Theme Editor finds a fresh install every time**
On a brand-new install - before you've opened a single theme in game - the Theme Editor could still
say the folder "doesn't look like the Arua game folder" even when you picked the right one. It now
recognises an Arua install from the game itself, not just from loose theme files that a fresh install
hasn't created yet, and sets up the theme folder with the full set of starter themes for you. Picking
the game folder, its Data folder, or the folder the game sits in all work.

**The window remembers its size when you close it**
Resize AruaManager and it now reopens at that size next time, instead of snapping back to the default.
This also fixes the window shrinking a little on every launch when it lived on a second monitor that
uses a different display scaling to your main one.

---

## 3.4.62

**Instance timers now match the real in-game schedule**
The Elite, Nightmare, Veteran and Visitor instance countdowns on the Timers tab now use each
instance's real times, which change from day to day through the week, instead of a rough repeating
estimate. Every firing due in the next 24 hours shows as its own countdown.

**Cleric helper: "Stop all" button**
The Stop button at the top of the Cleric helper is now "Stop all" and stops everything the cleric
is running in one press - casting, auto-heal (target and party), auto-bonfire and auto-recast -
not just the current cast. It's always available now, so you can stop a running auto-heal even
when nothing is mid-cast.

---

## 3.4.61

**Theme Editor works again after the latest Arua update**
The latest Arua update moved the game's UI files around, which left the Theme Editor unable to
find the game - and any theme you made came out looking like the default. Both are fixed: the
editor finds the game's new layout, sets up a starter theme for you automatically if your theme
folder is empty, and themes you save now apply in-game properly.

**The window remembers its position even when you quit from the tray**
If you close AruaManager to the system tray and then exit from there, it now remembers where the
window was, the same as a straight close did.

---

## 3.4.60

**The window remembers its size and position**
AruaManager now reopens at the size and spot on screen you last left it at - including
maximised - instead of always opening centred at its default size. It's on by default; turn
it off with "Remember previous window sizes" in Options if you'd rather it always open the
same way.

---

## 3.4.59

**Theme Editor is now open to everyone**
The Theme Editor tab is no longer limited to AruaAssistance holders. Turn it on from
Options > Tab Visibility if you don't see it.

**Five ready-made themes to start from**
The Theme Editor comes with five starter looks - Default, Ember, Neon, Glass and Boxy -
covering square, lightly rounded and rounded tabs. Pick one as a base to build your own, or
"Add to game" to use it as-is. The base list now puts Default first and marks a starter the
game doesn't have yet.

**Overlays can snap together**
Each floating overlay's title bar has a new magnet button, left of the ghost. Turn it on and
dragging the overlay snaps its edges flush against your other overlays - top, bottom or side -
so you can line them up into a tidy stack or row. Drag the top (or left-most) overlay of a
snapped group and the whole group moves together. Each overlay remembers whether its magnet
is on.

**Tidier overlay title-bar buttons**
The ghost and magnet buttons no longer show a stray box outline or a pale/yellow highlight
when pressed - they now match your theme, with the ghost turning white and the magnet taking
your accent colour when on.

**Cleric: fixed a crash when two copies were open**
Opening the Cleric overlay in two AruaManager windows at once could crash with a "file in
use" error. It no longer does.

---

## 3.4.58

**Spanish: the dropdowns read properly again**
With Espanol selected, some dropdown boxes showed the English wording until you opened
them - a size box reading "Medium" with "Mediano" only appearing in the list. The closed
box and the list now agree, everywhere. The How to use guides are in Spanish too, and the
Glass look redraws correctly when you change theme.

**Parties: Minimal info**
The Parties tab has a new **Minimal info** tickbox. Ticked, each member line shows just the
account and character name and hides the install location, resolution, window position and
monitor - handy when a party has several members and the lines wrap on a narrow window.
Untick it to see everything again.

---

## 3.4.56

**The app can now be shown in Spanish**
Options has a new **Language** section. Pick **Espanol** and the buttons, labels, tabs and
tooltips switch to Spanish; pick **English** to switch straight back. The Info tab shows a
Spanish version of the guide too. It is there to help players who do not read English
comfortably - the wording will not always be perfect, and game terms people actually say in
English (Cleric, buff, Bonfire, zuly) are left alone on purpose. Nothing about how the app
behaves changes with the language, and log files stay in English so problems can still be
diagnosed.

**Oro droptable: when each drop starts, not just how long until it**
The Coming Up list now shows each drop's start time in **server time** and in **your own local
time**, next to the countdown - the same three columns the event list has always had, so both
tables read the same way. Which boss drops there comes first in the row.

**Options is a little tidier**
The theme picker and the **Create / edit a theme** button now sit on the same line instead of
stacked, so the Appearance section takes up less room.

**Smaller things**
- Switching the language back to English now updates every tab, including ones you had not
  opened yet
- The **New Account**, **New Party** and **Import XML** buttons no longer show a stray
  underscore before the text

---

## 3.4.55

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Keybinds pad: a vertical bar, and on/off buttons for your hotkeys**
- The grid size now goes down to a single column - **1 x 4** up to **1 x 16** - for a bar of keys
  down the side of your screen, and a new **Tiny icons** size keeps it slim.
- A pad button can now be **Turn on/off** for Cleric Helper, Loot Tracker, No Thumbs or **All
  tools**. It switches those keyboard hotkeys on or off (so the keys work normally in chat or other
  programs) and shows green while they're on, amber while they're off. Find them at the bottom of
  each cell's list.
- Using those instead? Untick **Hotkeys menu in the pad's title bar** for a narrower pad.
- The pad's list now starts with your macros, and the "Click a key to send it" line is gone - the
  line under the buttons only appears to tell you what just happened.
- No Thumbs' **How to use** covers all of this.

**Cleric overlay: heal someone other than the leader**
The new **HEAL** handle on the overlay's right edge lists your ticked targets. Pick one and Heal
Leader and Auto-Heal Target cast Cure on them instead (handy for keeping a tank up for a while) -
the cleric still follows the leader afterwards. Pick the leader again, or restart, to go back.

**Cleric overlay: narrower sizes**
**Small** now makes the overlay narrower rather than shrinking everything, and the new **Compact**
size is half the width. Button names that don't fit go onto a second line.

**Timers: real start times, and timers at a clock time**
- The Upcoming Events list shows when each event starts in server time and in your own time, so
  events that repeat under the same name read as a schedule. Choose whether the overlays show a
  countdown, server time or local time.
- A custom timer can now go off **at** a server or local clock time ("17:32") as well as **in** a
  set time, and editing one lets you change the time left without restarting it.

**Appearance: Glass and Match game**
- **Glass** (Options > Appearance, Windows 11) gives the window a frosted Mica or see-through
  Acrylic background.
- **Match game** makes an AruaManager theme in the colours of one of the game's window themes.

## 3.4.54

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Cleric: Dash Support and Cast Targeted no longer steal focus**
Pressing Dash Support or Cast Targeted (button, hotkey or overlay) used to pull the cleric
window to the front. They now cast in the background like Bonfire and Follow Leader, so you
can keep playing in another window while they run.

## 3.4.53

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: stuck on "verifying license status"**
The online licence check now tries again by itself if GitHub is slow to answer. If it still
can't get through, the Options tab says why (no connection, GitHub not responding, or a problem
GitHub itself is reporting) and a **Retry Verification** button next to Unload License checks
again - no restart needed. A revoked licence now says so instead of showing "verifying" forever.

**Cleric: party members move up when someone leaves**
When one of your clients closes and leaves the party, everyone below them in the party window
now moves up a slot in the Cleric tab as well - Position 2 takes Position 1's portrait, and so
on. No more alert and no need to re-scan. If the last person in the list leaves, nothing changes.

## 3.4.52

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: first party buff still skipped with a low Heal delay**
Lowering the Heal delay also shortened the wait before a buff cast or Bonfire after a heal, so
the first buff could arrive while Healing or Cure was still casting and be lost. The Heal delay
now only spaces heals from each other - buffs and Bonfire always wait at least 1.5s after
Healing and 1.0s after Cure.

## 3.4.51

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: first party buff skipped after a Bonfire**
With Auto Bonfire on, a Cast All or auto-recast that started just after a Bonfire could lose its
first buff (Blessing Body), because the game was still casting Bonfire. Buff casts now wait for
Bonfire to finish, as they already did for heals.

## 3.4.50

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: Cleric helper setup wizard**
**🧭 Setup wizard** (next to Classic / Arua on the Cleric tab) walks you through setting up a
Cleric party step by step: your cleric, who to buff and finding their portraits, your Charm and
buff keys, cast and heal timing, following (including where to get the Follow skill), cast order,
hotkeys and the overlay - saying what each setting does. It opens by itself the first time you
visit the Cleric tab with nothing set up yet.

**Improved: Cast History has a Target column**
Each line now shows who was buffed and which buffs they got, in their own columns - party buffs
show as "Whole party". The export includes it too.

**Fixed: Dash Support missing a second cleric**
The Dash Support button now waits your full Cast delay between characters (and a little longer
for Dash's cooldown), so every ticked character gets it.

## 3.4.49

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Improved: no second copy while AruaManager is in the tray**
If AruaManager is minimised to the system tray and you open it again from a shortcut, it now says
it's already running in the tray and brings that one back, instead of starting a second
AruaManager next to it.

## 3.4.48

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: minimise to the system tray**
Tick **Minimise to system tray** on the Options tab and minimising - or closing with the window's
X - tucks AruaManager into the tray instead, so it can't be closed by mistake. Hotkeys, overlays
and auto-heal keep working. Double-click the tray icon to open it again, or right-click it and
choose **Exit AruaManager** to close it.

**New: Heal delay**
Next to **Cast delay** on the Cleric tab, **Heal delay** sets how long the next heal, Bonfire or
buff waits after each auto-heal (default 1400 ms). Try it lower to heal faster - if heals or buffs
start being missed, raise it again.

**Fixed: auto-heal waited before its first heal**
Switching Auto-Heal Target or Auto-Heal Party on now heals straight away, instead of waiting a
whole heal interval first.

**Fixed: custom run order kept switching targets**
With **Custom run order for Cast All** ticked and **Sequential** chosen, targeted buffs next to
each other in your list now all go on one target, then the next - instead of one buff on every
target in turn. Parallel works as before.

## 3.4.47

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Cast History showed buffs that weren't cast**
A cleric target that isn't full-buffed only gets Dash Support, but the history listed every buff
for it. The history now shows exactly what was cast and on whom: one line for the party buffs,
then one line per target with only the buffs that target got. Each line says what started it
(Cast All, Cast Targeted, Auto-recast...), and anything that may not have landed or was stopped
part-way is marked.

**New: export the Cast History**
**Export…** in the Cast History window saves it to a text file - handy when something didn't cast
and you want to look into it or send it to us.

**New: your own order for Cast Targeted, and "Do not cast"**
Tick **Custom order for Cast Targeted** on the Cleric tab to put the targeted buffs in your own
order. It's used by Cast Targeted, the targeted part of Cast All, and auto-recast. Both custom
order lists now have a **Cast / Do not cast** button on each skill, so you can leave skills out.

**New: skip Healing**
The **💊 Healing: cast / skip** button next to Cast All leaves Healing out of Cast All and Cast
Targeted (and their auto-recasts) - for targets that don't want it. Auto-Heal, Party Heal and Heal
Leader still work as normal.

## 3.4.46

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: make your own colour theme**
On the Options tab, under **Theme**, click **Create / edit a theme**. It starts from the theme
you've selected and lists every colour with what it's used for - click a colour square to pick a
new colour, or type a hex code like #3C82F0. The whole app, overlays included, changes as you
edit, and a small preview shows all the colours together. **Save and use** adds your theme to the
Theme list; **Cancel** puts things back as they were. The built-in themes are never changed - your
own themes can be edited again or deleted, and they're kept when you update.

## 3.4.45

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Custom overlay's Cleric section was missing buttons**
The Cleric part of the Custom overlay had fallen behind the Cleric tab's own overlay - no
Following ON/OFF, Auto-Heal Party, Auto Bonfire or Resurrect Leader, no button order, and no
cooldown times on the buttons. It's now exactly the same as the Cleric overlay, follows the same
**Overlay shows** ticks and **Arrange buttons** order, and the two always show the same state.
It also has a **Cast all on** list that folds out under the buttons.

**New: Cleric Parties 1-5 on the Custom overlay**
Tick **Party 1** to **Party 5** under **Cleric parties** on the Custom tab to give each its own
section on the Custom overlay, with its own status light. A party can be ticked once it's been set
up on the Cleric tab.

**New: arrange the Custom overlay before showing it**
The Custom tab's new **Overlay Layout** card shows a small preview of the overlay. Drag the
sections into the order you want - it works the same way for Vertical and Horizontal layouts, and
applies straight away even with the overlay open. **Reset order** puts the standard order back.

## 3.4.44

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: reset a custom timer**
Each of your own timers on the Timers tab now has a **↻** button that starts it again from its
full length. Handy for a boss that respawns 2 hours after it's killed: press ↻ when it dies and
the timer goes back to exactly 2:00:00 from that moment. A repeating timer resets to its repeat
length, and keeps its name, alert and repeats.

**Improved: Neon theme highlight is now pink**
The Neon theme's highlight colour was a bright yellow that made white text on it hard to read.
It's now a deep neon pink.

## 3.4.43

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: overlay said "Following ON" when the cleric wasn't following**
The Following button on the Cleric overlay now shows **ON** only when the cleric will really
follow after casts and heals - that needs a follow target marked with **F** (or **Send follow
after party buffs** ticked) and a Follow key set. Until then it shows **OFF**, and pressing it
tells you what's missing instead of looking like it worked.

## 3.4.42

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: party windows stacking in the middle of the screen**
On some PCs the game moved its window back to the centre after AruaManager had placed it, so a
whole party ended up stacked on top of each other. AruaManager now keeps putting each window
back in its set position for a little longer after launch - up to 10 seconds, or a minute with
**Slow client launch positioning** ticked in Options. If you drag a window yourself straight
after launching, it may snap back once before letting go.

**Improved: launch log shows where windows were placed**
If party positioning ever goes wrong, the launch log (PartyLaunch.log in your AruaManager
settings folder) now records where each window was found, where it was moved to, and why a move
failed - send it with your report.

## 3.4.41

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Bonfire skipped with Auto-Heal Target on**
Bonfire was often pressed while the cleric was still casting Cure, and the game ignored it. It
now waits a moment longer after a Cure before going out.

**Improved: Following ON also follows the leader**
Turning **Following** back ON on the Cleric overlay now follows the leader straight away, the
same as pressing Follow Leader.

**Improved: Warnings always on top**
Warning and confirmation messages now always appear on top of the game and the overlays, instead
of sometimes opening hidden behind them.

## 3.4.40

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Heals dropped when running two Cleric parties**
With two parties both running auto-heals and Auto Bonfire, heals were being lost on both
clerics. Their key presses sometimes arrived at almost the same moment, and the game ignored one
of them. Presses to different game windows are now always kept a moment apart; presses to the
same cleric are not slowed down.

## 3.4.39

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Crash with Bonfire while Following is OFF**
Casting Bonfire - by hand or with Auto Bonfire - while the overlay's Following was turned OFF
closed AruaManager with an error. It now just casts Bonfire and stays put.

**Fixed: Auto-Heal Party skipping heals with Auto Bonfire**
With Auto-Heal Target, Auto-Heal Party and Auto Bonfire all on, the party heal (Healing) was
often dropped. After each Bonfire both heals went out too close together, and the game ignored
the second. Now the party heal goes first, the next heal waits until the previous one has
finished, and each heal's timer counts from when it was actually cast.

## 3.4.36

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: Following ON / OFF on the Cleric overlay**
A new button under Follow Leader. Turn it **OFF** and the cleric stops following after casts,
heals, Bonfire, Purify and Dash Support, so a misclick can't walk it out of position. Press
**Follow Leader** (or the button again) to follow again. It starts ON each time you open
AruaManager.

**New: Auto Bonfire**
An **Auto Bonfire ON / OFF** button on the overlay, next to the Auto-Heal buttons. Turn it on
and Bonfire is cast straight away, then again each time its cooldown is over, plus 1 second. It
waits while buffs are being cast. Show or hide it under Overlay on the Cleric tab.

**New: Arrange the overlay's buttons**
**Arrange buttons** (under Overlay on the Cleric tab) lets you put the overlay's buttons in any
order - Cast All at the top, the auto-heals at the bottom, or any mix. **Reset order** puts them
back. Each party has its own order.

**New: Overlay size**
Pick **Small**, **Medium** (the original size) or **Large** for each party's overlay.

**Improved: Cleric tab layout**
The whole tab now scrolls as one page, so the buff list is no longer squeezed into a few lines on
a small screen. Settings are grouped under **Overlay** and **Buffs & Keys** headings, each with
its own Hide / Show button.

**Fixed: Unassigned buffs disappearing**
Any party buff whose key you clear now stays listed with a red **—**, ready to be given a key
again - not just the five standard ones.

## 3.4.35

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Party buffs disappearing from the Cleric tab**
Clearing a party buff's key (for example after a "key already used" warning) removed that buff
from the list for good, so it couldn't be cast or added to the custom run order again - Magical
Aura was the one most often lost. All five party buffs now always stay listed. One without a key
shows a red **—** and isn't cast; click it to give it a key again.

**Improved: Custom run order help**
The Cleric How to use guide and the README now cover the custom run order in more detail,
including skills with no key.

## 3.4.34

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: Custom run order for Cast All**
Cast All has always cast every party buff first, then every targeted buff. Tick **Custom run
order for Cast All** (under Follow key on the Cleric tab) to pick your own order - for example
Evasion Aura, Healing, Blessing Body, Power Support. Every party and targeted buff is listed with
a tick and up / down arrows; untick a skill to leave it out. A targeted buff goes on each target
in turn before the next skill. The order is used by the Cast All button, its hotkey, the overlay
and auto-recast of everything, and each Cleric party has its own. Leave it unticked and Cast All
works exactly as before.

## 3.4.33

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Cleric Parties 3 to 5 crashed**
Picking Party 3, 4 or 5 in the **Cleric party** dropdown, or pressing a button on one of their
overlays, closed AruaManager with an error. All five parties now work.

## 3.4.32

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: First party buff missed with Auto-Heal Party on**
With Auto-Heal Party running, the first party buff (Blessing Body) could still be missed, because
the cleric was still casting the party heal when it was sent. After a party heal, buff casts and
Bonfire now wait a little longer (1.5 seconds) before starting. After a single-target heal the
wait stays short.

## 3.4.31

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: Up to five Cleric parties**
The **Cleric party** dropdown on the Cleric tab now goes up to **Party 5**, so you can run up to
five clerics, each with their own party, at the same time. Every party works just like Party 2:
its own cleric, targets, settings (including Cleric Charm), hotkeys - listed as "Cleric Party 3"
and so on - and its own overlay, which opens beside the others. A new party starts as a copy of
Party 1's settings, without the hotkeys. **Saved parties** now save and load every party you have
set up in one go.

**Fixed: First buffs missed on auto-recast with auto-heal on**
With Auto-Heal Target and Auto-Heal Party both running, the first one or two buffs of an
auto-recast were often missed, because a heal had only just been sent. Every buff cast now waits
for a short quiet moment after the last heal before it starts, and holds the heals while it does -
so the whole set goes on. This applies to auto-recast, Cast Party Buffs, Cast Targeted, Cast All,
Dash Support and the party names on the overlay.

## 3.4.30

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**New: Auto-Heal Target and Auto-Heal Party**
Cleric Helper now has two auto-heals you can run on their own or together, each with its own
button on the overlay (show or hide each under Overlay shows) and its own hotkey:
- **Auto-Heal Target** casts Cure on your follow target (the leader).
- **Auto-Heal Party** casts Healing on the whole party.

How often each one casts starts at that skill's cooldown plus 10% - so at Charm 169 that's about
every 2.19s for Cure and 4.75s for Healing - and follows your Cleric Charm automatically. Type
your own number in **Auto-heal Target** or **Auto-heal Party** on the Cleric tab to override it,
or clear the box to go back to automatic. With both on, heals are kept at least half a second
apart so they never land on top of each other.

**Changed: Bonfire always goes first**
Pressing Bonfire with auto-heal on pauses the heals: Bonfire waits for a short quiet moment so
nothing else is being sent, casts, and then healing carries on - anything that came due in the
meantime goes straight after. Before, a busy auto-heal could stop Bonfire going off.

**Changed: Shorter labels on the Cleric tab**
"Purify cooldown" is now **Purify CD**, alongside the new Auto-heal Target and Auto-heal Party
boxes.

## 3.4.29

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: Party names on the Cleric overlay now cast everything**
Clicking a party member's name on the Cleric overlay's side tab only cast your targeted buffs.
It now works like Cast All: your party buffs first, then every targeted buff on just that
character. If you haven't set up any party buffs it casts the targeted buffs, as before.

**Fixed: Cast history now shows party buffs from Cast All**
Cast All's party buffs were never written to the cast history - only the targeted buffs were, so
it looked as if party buffs had been skipped. Both are now listed.

## 3.4.28

**Coming from 3.4.26 or earlier? Switch to the installer once**
AruaManager now installs and updates itself. Download **AruaManager-win-Setup.exe** from the
download page and run it once - your accounts and settings carry across. After that, every
update is one click on **Update Now**, and your pinned shortcuts keep working. See 3.4.27 below
for the details.

**Fixed: crash when saving a new party with a name already in use**
Saving a new party under a name another party already had closed AruaManager with an error. The
party form now says "A party with this name already exists" and keeps everything you entered, so
you can just pick another name.

## 3.4.27

**New: AruaManager now has an installer and updates itself**
Download **AruaManager-win-Setup.exe** from the download page and run it once. It installs
AruaManager for your Windows user (no admin needed) and adds Start menu and desktop shortcuts.
Your accounts and settings carry across automatically.

From then on, when an update comes out, choose **Update Now**: AruaManager downloads it, restarts
and stays in the same place, so your pinned shortcuts keep working. Pin the new shortcut the
installer makes - your old folder can be deleted once you're happy.

Windows may say "Windows protected your PC" when you first run the installer. Choose
**More info → Run anyway**.

Prefer no installer? The zip still works: extract it anywhere and run AruaManager.exe, and that
copy can update itself too.

**Your edited item names, helper spots and stat builds are kept safe across updates**
These are now saved with the rest of your settings instead of in the app's folder. If you
changed any of them in your old copy, make a backup there (Options → Backup Now) and restore it
in the new one.

## 3.4.26

**New: run a second Cleric party**
The Cleric tab can now run two parties side by side, each with its own cleric. Pick **Party 1** or
**Party 2** from the new **Cleric party** dropdown under Saved Parties to switch between them.
Each party has its own settings (so a different Charm is fine), its own overlay and its own
hotkeys - Party 2's keys appear as "Cleric Party 2" in the hotkey lists. Both parties can buff at
the same time.

**Saved parties now hold both Cleric parties**
Saving a party saves Party 1 and Party 2 together, and loading puts each one back where it was.
Parties saved before this update still load into the party you're viewing.

**New: cast on one character from the overlay**
The Cleric overlay has a **PARTY** tab on its left. Click it to slide out your party's names;
click a name to cast all your targeted buffs on just that character.

**New: cleric's name in the overlay title**
Tick **Cleric name in overlay title** (under Overlay shows) to show your cleric's name instead of
"CLERIC". It shows CLERIC when no cleric is picked or the cleric isn't logged in.

**Tidier Cleric tab**
The settings at the top of the Cleric tab now scroll when the window is small, so nothing gets
cut off.

**Safer party logins**
Parties are protected against the same game being opened twice if Login is triggered again
while a party is still launching.

## 3.4.25

**Fixed: Party window positions lost after removing a member**
Removing a member while editing a party could make the X / Y (and other settings) you then set
on the remaining members save onto the wrong member - so a game opened on your main monitor
instead of the second one. Edits now always stay with the member you changed.

If a party has been opening in the wrong place, edit it, check each member's X / Y (use Set to
pick them again if needed) and save. A member you've just added always starts at 0, 0, so set
its position before saving.

## 3.4.24

**Fixed: Parties logging in the wrong account when two characters share a name**
If two of your accounts each had a character with the same name, a party always launched the
first account's one. Parties now remember which account each member belongs to.

Parties made before this update are fixed the next time you edit and save them - unless the name
is on more than one account. In that case remove that member, add it again from the right
account, and save.

## 3.4.23

**Fixed: Cleric hotkey buttons drawn over the tab title**
The new hotkey buttons from 3.4.21 sat on top of the Cleric tab's heading. They're now back under
Hotkeys, in a tidy grid: "Hotkeys:" and Disable hotkeys on the first line, then every hotkey lined
up underneath. Any keys you'd already set are kept.

**New: Hide / Show for Hotkeys and Overlay shows**
The Overlay shows tickboxes are now in a grid under their heading too. Both sections have a
Hide button to fold them away and keep the tab tidy - Show brings them back. Hiding never changes
your keys or tickboxes, and the app remembers which you've hidden.

## 3.4.22

**New: Edit your custom timers**
Each custom timer on the Timers tab now has a pencil button next to Remove. Click it and the form
fills with that timer's settings - change anything, then Save changes (or Cancel). A new length
restarts the countdown from now; changing only the name, alert or repeats leaves it running.

## 3.4.21

**New: A hotkey for every Cleric overlay button**
Alongside Party, Targeted and All buffs and Purify, you can now set hotkeys for Dash Support,
Bonfire, Resurrect Leader, Heal Leader, Party Heal (and Party Heal 2 for a second cleric), Follow
Leader, Auto-Heal on/off and Pause All - on the new row under the Cleric tab's hotkeys. They work
like the others: click, press a key, Esc clears it, and you're warned if the key is already used.

## 3.4.20

**Fixed: Targeted buffs could be skipped on every other character**
When the same buff went on one character after another, the next one could be pressed before
the last had come off cooldown, so it was lost in game. This hit the Dash Support button, clerics
that only get Dash Support, and Parallel casting. Now:
- Dash Support and the Power, Damage, Battle, Hit and Critical Supports have cooldowns, worked
  out from your Cleric Charm like Cure and the others. Each shows its own Cooldown box - type
  over it if yours differs.
- A buff waits until it is off cooldown before going on the next character.
- Your Cast delay is now respected when moving from one character to the next, too.

**New: Choose whether Dash Support follows**
The Dash Support button no longer presses your follow key just because Send follow after party
buffs is ticked. It has its own tick, Send follow after Dash Support - unticked, it never follows.

**Fixed: Follow and Cleric headings in the target list**
The headings now sit directly over their tickboxes, so it's clear which is which.

## 3.4.19

**New: Dash Support button on the Cleric overlay**
One click casts just Dash Support on every ticked target - handy for getting the party moving
from one spot to the next. It's on the Cleric overlay and in the Custom overlay's Cleric section,
and you can hide it with the Dash Support tick under Overlay shows.

**New: Mark more than one cleric in your party**
The target list has a new Cleric column. Tick it for any target that's also a cleric and, like
your casting cleric, it only gets Dash Support unless Full buff cleric? is ticked - so a party
with several clerics isn't slowed down full-buffing them. The ticks are remembered for each
character and saved with your party.

## 3.4.18

**Fixed: Daylight saving tickboxes could be hidden on the Timers tab**
They now sit on their own line just under the Server and Local clocks, so they can't be cut off
on a narrower window.

## 3.4.17

**New: Daylight saving correction on the Timers tab**
If every event time is an hour out, because the server and your region change their clocks for
daylight saving differently, tick Daylight saving +1 hour or -1 hour beside the clocks. The
Server clock shows the corrected time, so tick whichever makes it match the game. Countdowns,
alerts and the overlay all follow it.

**Fixed: Editing an account could show characters from another account**
After editing one account, opening Edit on an account with fewer characters showed the earlier
account's extra characters in the empty slots, and saving would keep them. If you saved an
account while it showed someone else's characters, open Edit and remove them.

**Fixed: The Cleric overlay could keep saying Casting after a Cast All had finished**

## 3.4.16

**New: Warning when someone leaves the party**
If a party member logs off, everyone listed below them in the party window moves up a slot, so
their saved portraits now point at the wrong person. The Cleric tab now pops up an alert (like a
whisper alert) naming who to re-scan, and marks their rows "re-scan". If the last person in the
list leaves, nothing has moved and you won't be bothered.

**New: Resize and rearrange the Custom overlay**
- Tick Allow resizing the overlay on the Custom tab to drag the overlay to any size. Your size is
  remembered, and Reset size puts it back to normal.
- Choose Vertical (sections stacked) or Horizontal (sections side by side). Each remembers its own
  size.

**Fixed: Cleric stuck on "casting" and doing nothing**
If a Cast All or an auto-recast was interrupted (by loading a party or pausing, for example), the
Cleric tab could stay stuck thinking it was still casting: Cast All refused to start and nothing
was recast. Auto-recast could also get stuck at 00:00 and never fire. Both are fixed.

**Improved: Auto-Heal**
- Auto-Heal now waits while buffs are being cast or recast, so it can't get in the way, then
  carries on.
- With Auto-Heal on, your screen no longer jumps to the game every few seconds while you're
  using AruaManager.

**Improved: How to use guides**
Updated across the app for the latest changes, including a new Auto-Heal step on the Cleric tab.

## 3.4.15

**Fixed: The cleric followed a buffed character after casting**
Cast All (from the button, its hotkey or auto-rebuff) pressed your follow key at the end even
with "Send follow after party buffs" unticked, so the cleric walked off after the last character
it buffed. The same could happen after restarting a game if that character had been the follow
target. Now the cleric only follows when Send follow is ticked or a character has Follow ticked.

**Changed: Characters who log on start unticked**
A game you start while AruaManager is open now joins the Cleric list unticked, and is never
picked as your cleric by itself, so nothing gets buffed until you tick it. Your last-used cleric
is still picked when it logs on, and Load Party still ticks everyone in the party.

## 3.4.14

**New: Recommended stats for Knight and Bourgeois**
The Levelling Helper and the Stat Calculator's "Fill with recommended" now have full builds for
Knight and Bourgeois, all the way to level 228. Bourgeois keeps STR at exactly what your launcher
needs and puts everything else into CON and SEN for the most damage. Knight follows the classic
STR and CON build, adding SEN, then DEX and INT later on.

**New: "Are you sure you want to quit?"**
Closing AruaManager now asks first, so a stray click on the X doesn't close it. If you'd rather
it closed straight away, untick Ask before closing AruaManager in Options.

**Improved: Levelling Helper at the top end**
- Levels 210-228 now point you to Geb Desert's Amun Fighters and Amun Warriors for XP.
- Level ranges no longer go past 228. Some zones have monsters above the level cap, which used to
  show ranges like "Lv 225-240".

**Improved: Classes in the Stat Calculator are grouped by job**
Each first job is followed by its two second jobs: Hawker, Raider, Scout, Muse, Cleric, Mage,
Soldier, Knight, Champion, Dealer, Bourgeois, Artisan.

## 3.4.13

**Improved: Your settings now survive installing an update anywhere**
All your settings - Cleric keys and options, Timers, Loot Tracker, Options, the Stat Calculator
layout, past loot sessions and more - are now kept in your Windows user folder alongside your
accounts, instead of next to the app. If you unzip an update into a new folder, everything is
still there. The first time you open this version, your current settings are brought across
automatically - nothing to do.

**Improved: Backups include your saved parties and loot sessions**
Backup now saves everything, including saved parties. Restoring an older backup still works and
puts your settings where this version reads them.

**Fixed: Loading a saved Cleric party could list the same character twice**
After Load, a character could show up twice in the Cleric list. Each running game now appears
once.

**Fixed: Removing a custom timer removed every timer with the same name**
Two timers can no longer share a name - give each one its own. If you already had two with the
same name, the second now shows as "Name (2)" so you can remove them separately.

## 3.4.11

**Fixed: Custom timers vanished when the app was closed**
Timers you add on the Timers tab are now saved. Close the app and they carry on counting down,
and they stay until you remove them, or until a one-off (or the last repeat) runs out. If one
ran out while the app was closed, you get its alert when you open the app again, and a repeating
timer carries on from its next repeat.

## 3.4.10

**New: Resurrect Leader**
Cleric Helper has a new Resurrection skill - set its key under Purify on the Cleric tab. The new
Resurrect Leader button on the overlay selects the leader's portrait, casts Resurrection on them,
then has your cleric carry on following. Show or hide it with the Resurrect Leader tick under
Overlay shows.

**New: Skill cooldown countdowns on the Cleric overlay**
After you use Heal Leader, Party Heal, Bonfire, Purify or Resurrect Leader, the button counts down
until that skill is ready again. Enter your cleric's Charm in the new Cleric Charm box at the top
of the keys list and the cooldowns are worked out for you (every 10 Charm takes 1% off). Each
cooldown is shown beside its key, and you can type over any of them if yours differs. The countdown
is a reminder - you can still recast early.

**Changed: Tidier keys list**
The Cleric tab's keys list now lines up in columns - key, skill, effect, Party / Targeted, then
cooldown - so it's easier to read at a glance.

## 3.4.9

**Stability improvements**
General fixes to keep things running smoothly. No changes to how anything works.

## 3.4.8

**Stability improvements**
General fixes to keep things running smoothly. No changes to how anything works.

## 3.4.7

**Stability improvements**
General fixes to keep things running smoothly. No changes to how anything works.

## 3.4.6

**New: Repeat options for your own timers**
When you add a timer on the Timers tab you can now choose whether it repeats. Tick Repeat and set
how long until each repeat (it starts the same as the first run, but can be different), then pick
forever or a set number of times. Untick Repeat for a one-off timer that disappears once it's up.
The list shows "once", "every 30m" or "every 30m · 2 more" so you can see what each will do.

**New: How to use guides that show you, not just tell you**
- Guides that talk about an overlay now open it and point at its buttons, including the 👻 ghost
  button that makes the overlay click-through - ideal for leaving the Loot Tracker or Timers
  overlay over your game while you play.
- Accounts and Parties have a "Show me" demo that opens a new account or party form filled in with
  example details and walks through each part. Nothing is saved unless you click Save.
- The Stat Calculator can fill in an example level 200 Knight so you can watch every number update
  as you go through its guide.
- The Cleric guide now opens the overlay and walks through its buttons.

**Fixed: Greyed-out overlay buttons had no text**
On some themes, overlay buttons that were greyed out (like Pause and Stop when nothing is running)
showed as empty boxes. Their text now shows in grey until they can be used.

## 3.4.5

**New: Saved parties on the Cleric tab**
Set up your cleric, party members, follow target and portrait positions once, then save the whole
thing under a name - it's named after your cleric unless you change it. Saved Parties sits near the
top of the Cleric tab: pick a party and click Load to put everything back, including all your
Cleric settings. Members are matched by character name, and anyone who isn't logged in yet is
listed so you can start them and load again.

**New: Turn Cleric hotkeys on and off from the overlay**
The Cleric overlay can now show a Keybinds Enabled / Disabled button - one click turns every Cleric
hotkey off (so the keys work normally in other programs) or back on. Show or hide it with the new
Keybinds on/off tick under Overlay shows.

**New: Disable the Loot Tracker hotkey**
The Loot Tracker's Start/Pause hotkey has a Disable tick, so you can switch it off for a while
without losing the key you set.

**Changed: How to use guides updated**
The Cleric and Loot Tracker guides now cover saved parties, the overlay keybinds button and the
new Disable option.

## 3.4.4

**Fixed: How to use guides opening on the wrong monitor**
If AruaManager was on a second monitor, the How to use guide always opened on your main monitor
instead. It now opens in the corner of the AruaManager window, on whichever monitor it's on.

**Changed: Stat Calculator guide covers Compare and layout**
The Stat Calculator's How to use guide now explains Compare - putting 2 to 5 saved builds side by
side, with the first as the baseline and the rest showing what's higher or lower - and how to drag
sections around to arrange the page the way you like.

## 3.4.3

**Changed: Easier-to-spot install folder buttons**
The buttons for choosing your game folder on the Options tab were hard to see in dark mode. They
now use your theme's accent colour with a "…" next to the icon, and say what they do when you
hover over them.

## 3.4.2

**Fixed: Import XML buttons missing**
On the Accounts tab, Import XML could open a window with the Classic and Arua buttons cut off,
so you couldn't choose where to import. The window now sizes itself so both buttons always show.

**Fixed: Party position picker on a second monitor**
Setting a party member's X/Y on a second monitor with a different display scale could draw the
monitor outlines in the wrong place and put the red drag box off-screen, so there was nothing to
drag. The outlines and box now line up with your real monitors, and if a saved position isn't on
any connected monitor the box starts in the middle of your main screen.

**Removed: Parties monitor dropdown**
The Monitor dropdown on each party member didn't actually do anything - the game ignores it, so
a member set to Secondary still opened on your main monitor. It's gone to avoid confusion. Where
a window opens is set by its X/Y position (use Set to drag it onto any monitor), and your saved
parties are unaffected.

**Also in this update: everything from 3.4.1, in case you missed it**

**New: Use your own cleric or other tools alongside AruaManager**
AruaManager has never locked the game, but there was one catch: while AruaManager runs as
Administrator (which the Cleric Helper and Loot Tracker need), every game it launched ran as
Administrator too - and Windows then stops other programs from sending those games keys or clicks.
Options › Admin Options now has **Launch Games without Admin rights**. Tick it and games start
with your normal rights, so other cleric or third-party tools can still control them, while
AruaManager's own tools keep working. It's off by default, so nothing changes unless you tick it.

**New: A clear message if files are missing**
Opening AruaManager straight from inside the zip, or with only some of its files extracted, used
to end in a confusing error naming a missing file. It now tells you exactly what's wrong - extract
the whole zip first - and lists anything missing.

**Changed: Every button now looks the same**
Buttons across every tab and window now share one look - the same corners, borders, text size and
weight - instead of each tab having its own slightly different style. Colours still mean the same
thing: green to start, red to close or delete, your theme's accent for main actions. The Cleric
tab's top row of buttons is now an even height too.

**Changed: How to use guides only show what you have**
The guides no longer walk you through features your licence doesn't include.

**Fixed: Info tab corrections**
The licence section now correctly explains that licensed features unlock once the online licence
check completes at startup, and the saved-builds location for the Stat Calculator is now correct.

## 3.4.1

All of 3.4.1's changes are listed under 3.4.2 above.

## 3.2.63

**New: How to use guides on every tab**
Every tab now has a **❓ How to use** button. It opens a short step-by-step guide that sits beside
the app and outlines the part of the tab each step is talking about, so you can follow along and
set things up as you go. Use Back and Next to move through it, and close it any time. The Options
guide explains the less obvious settings - what the extra install locations are for, why Run as
Administrator matters, moving logins between servers, slow client positioning, how whisper alerts
work and hiding tabs you don't use.

**Changed: Tidier buttons**
The Overlay button now looks the same on every tab. On the Loot Tracker, Show ItemID, Start
Tracking, End Tracking and the hotkey button are all the same size, and the Parties tab's Minimise
All Clients and Close All Clients buttons have a bit more room around their wording.

**Changed: Custom tab layout**
The Custom tab is laid out like the Levelling Helper, with each section in its own panel.

## 3.2.62

**Changed: Update.bat no longer starts AruaManager for you**
Some antivirus software wrongly flagged the update zip, reacting to the updater copying files and
then starting a program straight away. Update.bat now just copies the new files over your install
and tells you when it's finished - start AruaManager from your usual shortcut afterwards. Nothing
else about updating has changed, and your settings are still left untouched.

## 3.2.61

**Fixed: Games launched from the Accounts tab couldn't be resized in game**
Logging in from the Accounts tab always started the game at the resolution set in Options, and
changing the resolution in the game's own settings then had no effect. Each install location in
Options now has a **Game sets size** tickbox next to Fullscreen. Tick it and logins from the
Accounts tab let the game use its own resolution setting, so you can change it in game as normal.
Parties still launch each member at its saved size.

## 3.2.60

**Ready for custom keybinds in game**
A future game update will let you put skills on any key you like, not just F1–F12. AruaManager
is ready for it now: every key you set on the Cleric tab - party buffs, targeted buffs, follow,
purify and the rest - can be any keyboard key, with any mix of Ctrl, Shift and Alt (for example
Q, Ctrl+Shift+3 or Num5). Click a key button and use the new **Press any key…** option, then
press the combination. The F-key grid is still there for quick picks, and all your existing keys
carry on working exactly as before.

**New: Warnings when a hotkey is already in use**
Setting a hotkey on the Cleric or Loot Tracker tab now tells you if that key is already taken.
If another part of AruaManager uses it, you're told exactly where. If another program on your PC
has it (Discord, Steam, overlays and so on), you're warned and can choose whether to keep it.

**New: Save, export and import Cleric settings**
The Cleric tab has **Save Settings**, **Export…** and **Import…** buttons at the bottom. Export
saves all your Cleric settings - keys, hotkeys, delays, follow and overlay options - to a file,
so you can keep a backup or copy your setup to another PC. Import loads them back in.

## 3.2.57

**Stability improvements**
General fixes to keep things running smoothly. No changes to how anything works.

## 3.2.56

**Fixed: AruaManager crashed when a login failed**
If logging in a single account went wrong - no ROSE folder set, TRose.exe missing, or the
Administrator prompt cancelled - AruaManager could crash with an error about the "calling
thread" instead of telling you what happened. It now shows the actual problem in a normal
message.

**Improved: Saved Stat Calculator builds survive updates**
Saved builds are now kept with your accounts, so they're still there if you install an update
into a new folder. Builds you've already saved are picked up automatically, and moved across the
next time you save or delete one.

## 3.2.55

**Fixed: Auto-recast cast targeted buffs after a party-only cast**
If you cast just your party buffs with auto-recast set to "All", the recast 15 minutes later
cast your targeted buffs as well. Auto-recast now only repeats what you actually cast: party
buffs alone come back as party buffs alone. Cast All+Targeted, or casting targeted buffs during
the countdown, still brings both back.

**New: Custom timers on the overlay**
Custom timers you add on the Timers tab now show on the Timers overlay and in the Custom
overlay's Timers section, in time order alongside the game events. Untick the new **Show custom
timers on the overlay** box under Add timer if you'd rather keep them on the tab only.

## 3.2.54

**New: Molten Shell**
Molten Shell (Quality 39) is now in the Launcher ammo list on the Stat Calculator.

**Fixed: Critical Damage on blue Karkia weapons was ignored**
Blue Karkia weapons carry a "Critical Damage 5%" bonus, which scanning used to skip. It's now
read when you scan the weapon, or you can type it into Define Gear as "Critical Damage+5%". It
raises the damage of your crits in the Damage Estimator and Critical Hit Estimate. It doesn't
change how often you crit. The exact size of the boost is still being checked against in-game
numbers.

## 3.2.53

**New: Gear scan overlay for the Stat Calculator**
Scanning a whole set of gear no longer means opening Define Gear for every item. Click the new
**📋 Gear Overlay** button next to Define Gear to open a small window that stays on top of the
game. Pick a slot, click **Scan Item** and hover that item in game until the countdown ends. The
item's stats fill that slot straight away, including any socketed gem, and a ✓ marks each slot
you've filled. The overlay also has its own scan delay and **Set Scan Area** button, so you can
set everything up without leaving the game. Clicking the overlay doesn't take focus from the
game, so the item's tooltip stays open for the scan.

## 3.2.52

**New: Move logins between Classic and Arua**
Picked the wrong server when importing your accounts during setup? The Options tab now has a
**Move Logins** row with two buttons: **Classic logins to Arua** and **Arua logins to Classic**.
Your accounts move across with their passwords and characters, so nothing needs entering again.
You're asked to confirm first, and any account already in the other list is left alone.

**Fixed: A removed party member couldn't be added back**
In the party editor, removing a member took their account out of the Add list for good, so you
had to close the editor to add them again. Removing a member now puts their account back in the
list. Removing one member also no longer clears the character choices from everyone else.

**Fixed: Login buttons out of line on the Parties tab**
When one party had a longer list of members, the Login, Edit and favourite columns for the
parties below it shifted to the right. Every row now lines up under the column headers.

## 3.2.51

**Fixed: Targeted buffs went to the wrong party member**
Party member clicks were landing slightly below where they should. With normal party icons
this usually still hit the right person, but with small icons it picked the member underneath
instead - skipping the first member and buffing the wrong people. Clicks now land exactly on
the member's name. This also fixes the same problem for Heal Leader, Follow and Purify.

**Improved: Small party icons at any interface scale**
With **Using small icons** ticked, Scan Party now reads the party panel properly at smaller
in-game interface scales (such as 1.0x), where names are drawn very small. Run Scan Party again
after changing your interface scale.

**Fixed: Rebuff and Bonfire switching to the cleric's window**
Clicking a button on the Cleric or Custom overlay could pull the cleric's window to the front
mid-cast, taking you out of the client you were playing. The overlays no longer take focus when
clicked, so you stay in your own window, just like using a hotkey.

**Improved: Tighter spacing on the Accounts tab**
Accounts whose characters fit on one line are back to compact rows. Only accounts with enough
characters to wrap onto extra lines get the taller row.

## 3.2.50

**New: Cleric targeting works with small party icons**
If the game's party panel is set to small icons, the party members sit so close together that
a targeted cast could select the wrong person, or nobody at all. Tick the new **Using small
icons** box under Scan Party, then scan again. Clicks now land right on each character's name,
so the right member gets selected.

**New: Minimise All Clients**
The Parties tab has a new **Minimise All Clients** button next to Close All Clients. It sends
every game window to the taskbar in one click. The button then changes to **Restore All
Clients**, which brings them all back.

## 3.2.49

**Fixed: The account editor was cut off in a small window**
Editing an account in a small window, or at a lower screen resolution, clipped the bottom of
the form - including the Save and Cancel buttons - with no scrollbar to reach it. The form now
scrolls when it doesn't fit, and looks exactly as before when it does. The login form had the
same problem and is fixed too.

## 3.2.48

**Fixed: Attack was wrong when carrying two glaives**
Last version worked out the off-hand glaive's contribution from your Dexterity alone. New
in-game readings from a high-Strength, low-Dexterity character show that isn't right - the
off hand scales with both stats together. Attack with two glaives was too low on
Strength-heavy builds and too high on Dexterity-heavy ones, by a wide margin at the extremes.
It now matches every reading taken so far. Carrying a single glaive was never affected.

## 3.2.47

**Fixed: Glaive attack was too high, and both glaives counted the same**
Glaive ATK was adding each equipped weapon's Attack Power twice - once inside the glaive
formula and once again as a general gear bonus - so the number shown was well above what the
game gives you. The two hands were also being treated as interchangeable and simply added
together. They aren't: the main hand does most of the work, an off-hand glaive on its own
leaves you unarmed, and when you carry two the off hand contributes on its own separate
scale. All of this is now measured from in-game readings and matches them exactly, including
dual-wielding.

## 3.2.46

**Fixed: The full-width drop strip vanished once you used it**
The label marking the full-width area at the top of the Stat Calculator hid itself as soon as a
section was dropped there, so there was no sign the area existed and nothing to aim at when
dragging a section back into it. It now stays visible whether or not it holds anything.

## 3.2.45

**New: Every class now has real skill numbers**
The Muse, Cleric and Mage spells have been measured, which completes all twelve classes. Every
attack skill in the Active Skills list now shows its real power and cooldown instead of "not yet
measured".

**New: Stun chance on the skill list**
Skills that stun now show it on their row - for example `Weapon 270 | CD 7.77s | 55% stun` - and
picking one fills in the Stun Success Estimator's base rate for you, saying which skill and level
it came from. Nine skills stun, and the figure changes with the level you pick.

**New: Full-width sections on the Stat Calculator**
As well as dragging a section into the left or right column, you can drop one into the strip
across the top to make it span the whole page. Useful for the wider sections like the formula
breakdown.

**Changed: Damage Estimator now uses the game's own damage formula**
It was using a formula from a community server emulator that turned out to work quite differently
from the real game - it subtracted the target's defence where the game divides by it, and ignored
your Sense and the target's Dodge entirely. Damage figures will be noticeably higher than before,
and Sense now affects them. It remains an estimate and is still marked work in progress.

**Fixed: Triple Shot counted as a single hit**
Both the bow and gun versions were treated as ordinary weapon attacks rather than 3-hit skills.

## 3.2.44

**Fixed: Cleric hotkeys stayed active when the tab was hidden**
Hiding the Cleric tab left its hotkeys registered, so a key bound there - Page Up and Page Down
by default - kept being captured from every other program on your PC even though the tab was not
visible. Hiding the tab now releases them, and showing it again puts them back. Your bindings are
kept either way.

**New: Disable hotkeys**
A checkbox on the Cleric tab's Hotkeys row releases all of them at once, for when you want the
tab open but the keys free for something else. Again, your bindings are kept.

## 3.2.43

**New: Rearrange the Stat Calculator to suit you**
The Stat Calculator is now a two-column page and you can drag any section by its title bar to
move it between columns or reorder it. Your arrangement is remembered, along with which sections
you left collapsed, and a **Reset layout** button at the foot of the page puts everything back.

Passive Skills and Active Skills are now separate sections rather than two lists sharing one box,
so neither gets squeezed when you move it. The Points summary can also be collapsed now.

**New: Base classes on the Stat Calculator**
Soldier, Muse, Hawker and Dealer can now be picked as well as the eight second jobs, for planning
a character before level 70. Passive skills correctly stop at the base job's own range — a
Soldier caps where a Knight would carry on.

**New: Scout bow skills**
Aim Shot, Hawk Shot, Eagle Shot, Double Shot, Triple Shot, Binding Arrow, Shackle Arrow and
Poison Arrow all have real power and cooldown figures now, as do the last two Raider skills.
Only the Muse, Cleric and Mage spells are still to be measured.

**Fixed: Heals and summons listed as attack skills**
Healing, Cure, Bonfire, Purify and Resurrection were showing in the Active Skills list for Cleric
and Mage. They are not attacks, so they have been removed.

## 3.2.42

**Fixed: Magic and multi-hit skills were treated as weapon attacks**
Every skill except a handful was showing as a Weapon attack, including ones that are clearly
magic — Spirit Heart, Flame Hawk, the Zuly skills, Poison Shuriken, Spiral Kick and others — and
the multi-hit Double Slash, Triple Slash and Twin Shot. That was not just a wrong label: the game
uses a different damage formula for each type, so those skills were being costed the wrong way.
14 skills now read as Magic and 5 as Continuing.

**Fixed: Crafting and trade skills listed as attack skills**
Dealer, Bourgeois and Artisan were showing Discount, Overcharge, Craft Mastery, Item Craft, every
weapon and armour craft, Gem Cutting, Item Divide, Item Refine and the rest in the Active Skills
list. These are passives and belong in the passive list only. Artisan now lists 8 attack skills
instead of 28, and Bourgeois 10 instead of 27.

## 3.2.41

**Fixed: Active skills were not saved with a build**
Saving a build kept your passive skills but quietly lost your active skill choices - reopening
the tool showed them all back at 0. They are now stored properly. Builds you saved before this
version never recorded those choices, so you will need to set them once more.

## 3.2.40

**New: Active Skills on the Stat Calculator**
The Stat Calculator now lists the attack skills your class can learn, next to the passive list.
Pick a level and you will see that skill's damage type, its power, and how long its cooldown
actually is for your character - Charm reduces skill cooldowns, so the number changes as you
respec. Clicking a skill also fills in the Skill Damage Calculator below it.

Power and cooldown figures have been measured in game for the Soldier, Dealer and Hawker trees,
which covers Knight, Champion, Bourgeois, Artisan, Raider and Scout. Cleric and Mage skills are
listed but their numbers are still being collected - those levels say "not yet measured" rather
than showing a made-up value.

There are also **Hide bow** and **Hide crossbow** checkboxes, which take those weapons' skills
out of both lists if your build never uses them.

**New: Skill Cooldown Reduction in Current Values**
Every 10 Charm takes 1% off your skill cooldowns, and the Stat Calculator now shows what your
build actually gets. Cleric buffs do not change it, so it reads the same buffed or unbuffed.

**Fixed: Skill damage was being worked out the wrong way**
The Skill Damage Calculator used a single formula for every skill. The game actually uses three
completely different ones depending on whether a skill is a weapon attack, a magic attack, or a
multi-hit "continuing" attack, and it treats players and monsters differently again. All of that
is now in place, along with the target's Defence, Magic Resistance and Dodge, which it previously
ignored.

Double and triple attacks were also being read wrong. The game's tooltip shows the combined
damage for a double attack but the per-hit damage for a triple, so both are now shown clearly as
per-hit and total.

**Fixed: Typing in the Damage or Critical estimators could freeze the app briefly**
Every character typed was rebuilding the whole skill list behind the scenes. It now only rebuilds
when something that affects it actually changes.

**Fixed: Skills were not saved with a build**
Saving a build now keeps your active skill choices along with everything else, and anything you
have not set is stored as 0 rather than being guessed.

## 3.2.39

**New: Account email**
Accounts can now record the email they are registered under. It sits under the password on the
account edit screen and is entirely optional.

Emails stay hidden on the Accounts list until you press the new **Show email** button beside the
search box, so nothing personal is on screen unless you asked for it. Stream mode hides the
email the same way it hides the account name, and the button resets to off each time the app
starts.

**New: Skill Cooldown Reduction on the Stat Calculator**
Charm reduces skill cooldowns by 1% for every 10 points, and the Stat Calculator now shows what
your build actually gets. The 10 Charm every character starts with does not count toward it, so
a fresh character correctly reads 0%.

It appears under Current Values, in the cleric-buffed column, and as a row when comparing
builds. Cleric buffs do not change it, so the buffed figure always matches the unbuffed one -
gear and passive skills do still count.

## 3.2.38

**The Accounts tab has changed — please read**
Two things are different on the Accounts tab in this version. Nothing you have already saved is
altered or lost, but saving an account now asks for more than it used to.

**Changed: Saving an account now requires a few details**
An account needs a username, a description and at least the first character name before it will
save. Parties are built from those details, so an account missing them could be saved but could
never actually be added to a party — which was easy to hit and confusing when it happened.

You will also see a warning if you save an account with no password. That still works and is
still allowed, but a party cannot log that character in without one, so it is worth knowing.

If you edit an older account that is missing a description or a character name, it will now ask
you to fill those in before it will save again. Your existing accounts are untouched until you
edit them.

**Fixed: Character lists not lining up**
Accounts with several long character names stretched the Characters column much wider than the
rest of the table, which pushed the buttons on the right out of view and left rows looking
staggered depending on how many characters each account had. Long lists now wrap onto a second
line instead of stretching, and every row uses the same column widths no matter what order your
accounts load in.

## 3.2.36

**New: Update without losing your pinned shortcut**
Downloads now include Update.bat. Extract the zip anywhere, run Update.bat from inside it, and
tell it where AruaManager currently lives — it copies the new version over your existing
install and starts it again. Because the app stays in the same folder, any Start menu or
taskbar shortcut keeps working, and your settings are untouched.

Extracting to a brand new folder still works as before, but that is what breaks a pinned
shortcut and means re-pinning it each time.

## 3.2.35

**Fixed: Update download reported as a threat**
The previous version added an Update Now button that installed updates in place. Windows
Defender flagged part of how it worked as a threat — a false alarm, but not something to leave
in place, so that button has been removed. Updates are downloaded from the browser again, as
before.

If you saw a warning downloading 3.2.34, nothing was wrong with your computer or with
AruaManager; the file is safe to delete and this version replaces it.

## 3.2.34

**New: Update without reinstalling**
The update notice now has an Update Now button. It downloads the new version, installs it over
your existing copy and restarts — so the app stays where it is and any Start menu or taskbar
shortcut keeps working, instead of you having to extract a fresh copy and re-pin it. Your
settings are left alone. The Download button is still there if you would rather do it yourself.

**Fixed: Characters column sat too high on the Accounts tab**
The list of characters was aligned to the top of its row while the alias and account name
beside it were centred, so the three columns did not line up.

## 3.2.33

**Fixed: Gems not counting in empty gear slots**
In the Stat Calculator, a gem socketed into a slot with no item text written in was ignored, so
its bonus was missing from your totals. Gems now always count unless the socket is set to None.

**Improved: Clearer placeholder gear**
The example text in Define Gear now starts with "example:" so it is obvious at a glance which
slots you have filled in and which are just showing a sample. It still disappears as soon as
you click into the box.

## 3.2.32

**Fixed: Two update notices when running as Administrator**
If AruaManager was set to always run as Administrator, the update notice appeared twice — you
clicked Later on the first, then the same notice returned as the app finished opening. It now
appears once.

## 3.2.31

**New: Your own timers**
The Timers tab now lets you add countdowns of your own. Give it a name, say how long it runs
and how much warning you want, and it sits in the list alongside the game events. Type the
length however suits you — 02:00:00, "2 hours", "90 mins" and "1h30m" all work. Timers repeat
until you remove them with the ✕ beside the row, and last for the current session.

## 3.2.30

**New: Purify**
Purify now has its own keybind on the Cleric tab, under Bonfire, plus two overlay buttons.
Purify Leader cleanses the leader and goes back to following them, the same as Heal Leader.
Purify All works through every ticked target in turn, waiting for the skill's cooldown between
each — that wait is adjustable, and defaults to 5 seconds. Both buttons can be hidden under
"Overlay shows", and both can be given a hotkey alongside the existing buff hotkeys.

## 3.2.29

**Fixed: Accounts only allowed five characters**
An account can hold six characters in game, but the Accounts tab only had room for five. There
is now a sixth slot, with its own note field like the rest. Existing accounts keep everything
they already have and simply gain the extra row.

## 3.2.28

**New: Second Cleric**
If you run a second cleric purely for healing, tick Second Cleric on the Cleric tab and pick
its client. A Party Heal 2 button then appears on the overlay to heal with it on demand, and
Bonfire lights both clerics from a single press. It never casts buffs — Cast All and targeted
buffs stay with your main cleric.

## 3.2.27

**Fixed: Regression on Cleric skills**
Auto-Heal and Heal Leader could fail to cast unless the cleric's window was the active one,
and sometimes brought that window to the front when they did fire. Both now cast reliably
while you carry on playing in another client, as they did before.

## 3.2.26

**New: Buff party members who aren't your characters**
The Cleric tab has an Add Target button next to Scan Party. Type the character name of anyone
else in your party and they join the target list, so you can buff them the same as your own
characters — Scan Party will find them, or you can set their portrait by hand. Added party
members last for the current session and can be removed with the ✕ button beside their row.

## 3.2.25

**Fixed: Bonfire needed pressing twice**
Bonfire could fail to cast on the first press, doing nothing until you pressed again or
switched to the cleric's window. It now casts first time, without pulling the game window in
front of whatever you're doing.

**New: Bonfire resumes following**
If you have a follow key set, the cleric now goes back to following the leader after casting
Bonfire, the same as it does after healing.

## 3.2.24

**UI enhancements and quality of life improvements**

**New: Choose which buttons appear on the overlay**
The Cleric tab's "Overlay shows" options now cover Heal Leader, Party Heal, Follow Leader and
Bonfire as well, so you can hide any button you don't use and keep the overlay to just the
controls you want. Everything stays visible until you turn it off.

**New: Bonfire shows a countdown**
After casting Bonfire the overlay button counts down from 12 seconds, so you can see at a
glance how long is left. You can still press it at any time — it's a reminder, not a lock.

**New: Set how often Auto-Heal casts**
Auto-Heal used to fire on a fixed two-second beat. You can now set the interval yourself,
including part-seconds such as 1.5, and choose whether it casts Cure on the party leader or the
party-wide Healing skill.

**Improved: Healing and Bonfire no longer take over your screen**
Bonfire, Heal Leader and Follow Leader used to bring a game client to the front when used, and
Bonfire sometimes needed pressing twice. They now work first time and leave whatever you're
doing alone.

## 3.2.23

**Fixed: The update notice could fail to appear**
When AruaManager found a new version while it was still starting up, the notice telling you
about it could fail to open, so there was nothing to click even though an update was waiting.
It now appears as intended.

## 3.2.22

**UI enhancements and quality of life improvements**

**New: Remember overlay positions**
A new option under Options keeps each floating overlay where you put it. Drag the Cleric,
Custom, Loot, Storage or Timers overlay to wherever suits you and it reopens there next time —
each one remembered separately. Turning the option off leaves your positions saved, so you can
switch it back on and pick up where you left off.

**Improved: Buffing no longer takes over your screen**
Casting used to pull each game client to the front in turn, interrupting whatever you were
doing. Buffs, heals and follow now reach your clients far more quietly — your mouse stays where
you left it, and you can keep playing on another character while a party is buffed.

**Fixed: Follow not working after buffing**
The follow key sent after a buff cycle could fail to reach the cleric, leaving it standing
still instead of following the leader. Follow Leader and Heal Leader were affected in the same
way. Both now work as intended.

## 3.2.21

**Fixed: AruaManager would not open if a save file was damaged**
If your accounts file became corrupted — usually after a crash or forced shutdown while it was
being saved — AruaManager closed instantly with no window and no message, so there was no way
to tell what was wrong. It now opens normally, sets the damaged file aside as a .corrupt copy
so it can be recovered, and records what happened. Restoring a backup, or simply re-adding the
accounts, gets you going again.

## 3.2.20

**Fixed: AruaManager could fail to open with no error at all**
If something went wrong while starting up — particularly the new whisper alerts or update
check — the app could close instantly with no window and no message, so there was nothing to
report. Those two features can no longer stop AruaManager opening: if either fails it is
simply switched off and the app carries on.

**New: Errors are now reported instead of vanishing**
Anything that does go wrong is shown on screen and written to AruaManager-crash.log next to
AruaManager.exe, so a problem can actually be described rather than just "it won't open".

## 3.2.19

**Fixed: New installs skipped the setup wizard**
The download accidentally included a file marking setup as already done, so anyone installing
fresh never saw the first-launch wizard and was never asked for their ROSE folder. Downloads
no longer carry it, and a new install now starts the wizard as intended.

**Fixed: Downloads included leftover settings and logs**
A couple of settings files and a diagnostic log were being packaged with the download by
mistake. They're now excluded, so an update can't overwrite your own preferences.

## 3.2.18

**New: Choose how long alert pop-ups stay**
The Timers tab now lets you set how many seconds a pop-up stays on screen — useful if you're
usually alt-tabbed into the game and eight seconds isn't long enough. Set it to 0 and the
pop-up waits until you click it.

## 3.2.17

**Fixed: Event alerts repeating over and over**
An event alert kept firing about once a minute until the event started, so two warning times
could produce dozens of notifications — including ones at times you never set. Each warning
now sounds exactly once per event, as intended.

## 3.2.16

**New: Cast History**
A History button on the Cleric tab shows what has been cast this session, when, and whether it
reached the client — so "did that last auto-recast actually fire?" no longer needs guessing.

**New: You're told when a buff doesn't land**
If AruaManager can't bring a client to the front, its buff keys can end up going nowhere. That
used to happen silently. It now says which character was affected, both in the status line and
in the Cast History.

**New: Closed clients are noticed**
If a game client you're buffing closes or crashes, the Cleric tab now tells you and skips it,
instead of quietly casting at a client that is no longer there.

**New: Party launches are checked**
After launching a party, AruaManager counts how many clients are actually running and warns
you if any didn't make it — catching the case where a client starts and then dies at the login
screen.

## 3.2.15

**Fixed: Targeted buffs going to the wrong party member**
When two party members had similar names — "momoi" and "Momiji", for example — Scan Party
could pair them with each other's rows in the party panel. Casting then selected the wrong
character, so one member was buffed twice and another was skipped entirely. Scanning now
matches the most specific name first and never assigns one party row to two members. If you
have been affected, re-run Scan Party once and the positions will correct themselves.

## 3.2.14

**Fixed: Update downloads**
The download attached to each update now publishes reliably.

## 3.2.13

**Fixed: Update downloads**
The download attached to each update now publishes reliably.

## 3.2.12

**Fixed: Downloads are now attached to each release**
Update notifications pointed at a releases page that had nothing on it, so there was no way to
actually get the new version. Builds now publish the download alongside the update notice.

## 3.2.11

**Fixed: Cleric levelling build was wrong**
The Levelling Helper's Cleric build said "INT until 300" — but the level cap is 228, and INT
can only reach 320 without gear, so that advice wasn't achievable. It now maps out the whole
route level by level: pure INT until it caps at 320 around level 147, then Charm to 150 by
163, then Dex to 320, finishing at INT 320, Dex 320, Charm 169 and Str 46 at level 228. Every
step has been checked against the stat points you actually have at that level.

**New: Charm shown in levelling builds**
Build recommendations can now include Charm, which the Cleric build needs. It appears in the
Levelling Helper alongside the other stats and can be edited in Edit Builds.

## 3.2.10

**New: Update checking**
AruaManager now tells you when a newer version is out. It checks quietly when the app starts
and shows you what changed, with a link to download it. There's also a **Check for Updates**
button and a **What's New** button in Options if you'd rather look yourself.

**New: Show or hide Cleric buttons on the combined overlay**
The Cleric tab's "Overlay shows" checkboxes now apply to the Custom tab's combined overlay as
well, so a button you've hidden stays hidden in both.

**Improved: Search boxes now say "Search"**
The search boxes on Accounts and Parties show a faint "Search" hint until you start typing.

## 3.2.9

**New: Backup & Restore**
Save everything AruaManager remembers — accounts, parties, Cleric keybinds, saved builds,
item names and all your settings — into a single file. Restore it after a reinstall or on
a new PC. Find it at the bottom of the Options tab.

**New: Whisper alerts**
Get a sound and a pop-up when someone whispers you, telling you which of your characters
received it. Useful when you're running several clients and most windows are hidden.
Turn it on in Options under Alerts. Needs Npcap and Administrator, same as the Loot Tracker.

**New: Event alerts**
The Timers tab can now warn you before an event starts, with two separate warning times —
say 15 minutes to wrap up what you're doing and 5 to be in position. Choose which events
you care about, pick the sound, and place the pop-up wherever suits you (or drag it there).

**New: Search on Accounts and Parties**
A search box at the top right of both tabs. Searching finds accounts by character name and
by your own notes, so "which account is my cleric on?" is now one search.

**New: Close All Clients**
One button on the Parties tab closes every running game client. Each one is asked to close
properly so the game logs out cleanly.

**New: Character notes**
Every character now has a note field — "needs weapon upgrade", "bank mule", whatever helps.

**New: Session history**
The Loot tab now has a History button listing your past sessions with the items and Zuly
earned in each, so you can see what a night actually made.

**New: Follow Leader button**
Added to the Cleric overlays. Re-targets the leader and presses your Follow key, for when
the cleric gets knocked off following.

**Fixed: Buff timer counted from the wrong point**
The buff countdown measured from the last buff cast instead of the first. Since each buff
starts expiring the moment it lands, the timer ran a few seconds long and auto-recast fired
late, leaving buffs briefly dropped. It now counts from the first buff.

**Fixed: Buffs missing a character after using Tile**
Tiling client windows resized them, which quietly invalidated the party-panel positions
saved by Scan Party. Casting then clicked the wrong spot. The app now spots this, re-scans
automatically, and marks any client that still needs re-scanning.

**Fixed: Settings forgotten on restart**
If AruaManager was installed somewhere Windows protects — Program Files, for example — it
couldn't save your Options settings and said nothing about it, so they reset every launch.
It now saves elsewhere automatically, and tells you if a save ever fails.

**Improved: Timers tab**
Events are now laid out as a table showing when each one starts, with anything imminent
highlighted. Added filters for Monster Hunts and Sun God, and the Oro drop lists are now
properly aligned and easier to read.

**Improved: Options tab**
Split into clearly separated sections, and every tab now shares the same background.

**Improved: Importing accounts**
The import prompt no longer makes Classic the easy accidental choice, warns that Classic and
Arua keep separate lists, and highlights whichever server you've set as your default.
