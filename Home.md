Эта страница доступна на [Русском](Home-RU)
***

# Introduction

Движок имеет возможность добавлять оутпуты прямо на ходу через инпут **AddOutput**. Этой фичей активно пользовались мапперы мультиплеерных карт в таких играх, как Counter-Strike Source, Synergy, Obsidian Conflict и т.д. Я делал подобные карты для мода Obsidian Conflict в районе 2010 - 2012 годов. С помощью **AddOutput** можно было заниматся костыльным програмированием - создавать игровые режимы, экономику, инвентарь на игроках, особых нпс, специальные энтити. А ведь в то время еще даже не существоало vscript!

Эта система хоть и гибкая, но очень неудобная и громоздкая. То что описано выше было невероятным безумием из миллиона энтитей в Hammer, похожее на прародитель *Blueprints From Hell*. Но даже сейчас, чтобы сделать простешую логику лифта с кнопками, приходится создавать несколько логических эниттей, а потом все это связывать. Чтобы исправить какую-либо логическую ошибку, приходится полностью перекомпилировать карту.

В какой-то момент мне это надоело, я решил удалить всю логику из Hammer и перенести ее в Lua, чтобы нам не пришлось ради одной кнопки переделывать всю карту. Или еще один отстойны вариант - создавать собсвенную скриптовую энтить кнопки/двери/лифта.

# Основные сведения

**Map Logic Controller** (short `MapLogic`) allows you to setup the Inputs/Outputs logic on map from Lua.
If you don't understand what I'm talking about, please refer to the official documentation [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/Inputs_and_Outputs).

Контроллер использует **AddOutput** для добавления новых оутпутов энтитям:
https://developer.valvesoftware.com/wiki/AddOutput

Чтобы ловить эти оутпуты на Lua стороне, контроллер использует метод `ENTITY:AcceptInput`:
https://wiki.facepunch.com/gmod/ENTITY:AcceptInput

The controller is a server-side *point* entity, which makes it possible to create outputs in Lua scripts for map entities.
Thanks to this, you can easily configure the complex logic of mechanisms, elevators, doors, combination locks, trains - everything that in **Hammer** turns into a living hell of dozens of logic entities, millions of outputs, and is often an impossible task.

Technically **map_logic_controller** recognizes inputs and calls the binded Lua functions.
These inputs are a callback from the outputs added using **AddOutput**.
Outputs are added in the code via the **MetaTarget** object in the `OnMapLogicInitialized` hook.

- [MetaTarget definition](MetaTarget-definition-RU)
- [How to use MetaTarget (OnMapLogicInitialized)](How-to-use-MetaTarget-RU)

Additionally don't miss:

- [Infinite loops](Infinite-loops-RU)
- [Entity.Input method behavior](Entity.Input-method-behavior-RU)

# Console commands

* Console command `map_logic_reset` - Removes the old controller and creates a new one. Forces the entire map logic to be initialized again. Please don't use this too many times.

* Console variable `map_logic_override ""` - Overrides map name for which the controller will initialize the logic. This way, you can make several presets for one map. The value of the variable is not saved, so you need to set it when the server starts in `autoexec.cfg` or `server.cfg`.

# Несколько простых правил

- **Не создавайте контроллер слишком часто.** Каждая инициализация логики добавляет оутпуты для нового контроллера. Оутпуты нельзя удалить, это не предусмотрено движком. Если контроллер удален, то оутпуты взываются в пустоту - в этом нет ничего плохого, но я не знаю как себя поведет движок если оутпутов станет сотни или тысячи.

- **Не создавайте несколько контроллеров одновременно.** В любом случае код написан так что будет работать только один из них, однако вызывать будет первый, а функции будут перезаписаны последним, я не могу предсказать как это себя может повести.

- Контроллер создается при старте карты в хуке `InitPostEntity` под названием `MapLogicSpawn`, вам не нужно его спавнить. Если вы хотите пересоздать контроллер, то сначала удалите старый, либо используйте консольную команду `map_logic_reset`.

# Полезные советы для мапперов

* Разблокируйте все двери лифтов в Hammer, чтобы не писать лишний код.

* Звуки кнопок лифта удобней воспроизводить в Lua, так можно определить работает ли ваш скрипт.

* Замкните путь лифта из path_track в кольцо для быстрой перезагрузки скриптов.
Repeat path tracks in the ring for hot reload.

# Security recommendations

It is important to understand that I am not responsible for the scripts that people make for their maps. This entity **is not** an alternative to `lua_run`, it **does't run code** and is not created from **Hammer**. This entity is designed to give easy control over the map logic from Lua scripts, but everything that the author of the script will write lies on his conscience.

> Не пытайтесь вшить скрипт внутрь карты или как-то спрятать его, или еще хуже обфусцировать или шифровать. Вы можете распространять свой скрипт в аддоне с картой или отдельным аддоном. В один аддон можно класть сразу множество пресетов логики, в том числе и для разных карт.

On Lua you can do anything, starting from simple prank, ending with major security things. Do not try to create secret buttons that give some goods or admin-access to player. This is similar to what if you used `lua_run` for fun, don't do that! **Please note that it is bad form to check access to secret rooms by SteamID. Please do not kick or ban players on your maps, this is a very bad thing.**

# Use cases

In general, with this addon, you can easily create logical things that are too cumbersome in **Hammer**. Elevator from *func_tracktrain* for 5 floors? Easy! As usual, create an elevator, its path from *path_track*, 5 buttons in the elevator and each on the floor. Give them all a name, you don't need anything else in **Hammer**. Now just get these entities in the code, and write all logic in Lua - add the necessary outputs and call the inputs via `Entity:Fire` to open the doors and start/stop the elevator. You don't even need to setup the sounds in **Hammer**, because they can be played directly from Lua!

For an RP maps, you can, for example, add buttons for certain jobs. You can setup the logic for different gamemodes, events, weathers or seasons, and switch them using `map_logic_override`. In theory you can change or fix the logic on all current maps if you rename all the necessary entities. However, this will not work on outputs with **targetname** `!activator`, `!caller`, `!self`, `!player`. **Unfortunately, there is no way to delete an already added output from the entity. Alternatively, you can mute them all via `GM:AcceptInput`.**

For **gamemode** specific maps, you can do things like repairing mechanisms, interactive start of the generator in zombie-modes, electronic electronic combination locks. You can, for example, give the opportunity to break the elevator, and then fix it, or disable certain floors. All this is impossible in **Hammer**, but in your scripts you can control it as you like, any bug can always be fixed.

For a coop-maps or a story-maps, you can setup the NPC spawn logic, control waves of enemies and the spawn of bosses. Launch complex scenes and script events by triggers and buttons, give players ammunition and weapons without ugly manipulations with **Hammer** entities! You can easily use all advantages of Lua, create timers, logical if else, switch-case, mathematical operations, calculating integrals, getting computer time... The possibilities of using this addon are limited only by your imagination.
