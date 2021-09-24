Эта страница доступна на [Русском](How-to-use-MetaTarget-RU)
***

Create a new script in the `autorun/server` folder, add the `OnMapLogicInitialized` hook.
In fact, this code can be run from anywhere on the **server side**.

```lua
local function Init(controller, mapName)
	-- always check mapName to prevent script errors on other maps
	if mapName ~= "rp_pb_industrial17_v2" then
		return
	end

	local button1 = controller:GetMetaTarget("start_button_no")
	button1.OnPressed = function(ent, activator)
		print(activator, "just pressed", ent)
	end
	button1:Fire("Press") -- for test only

	local testActivator = button1[1] -- the first button activates the second button

	-- if entity has no name, we can pass it directly
	local button2 = controller:GetMetaTarget(ents.GetMapCreatedEntity(2591))
	button2.OnPressed = function(ent, activator)
		print(activator, "just pressed", ent)
	end
	button2:Fire("Press", nil, 1, testActivator, testActivator) -- delay 1 sec, activator is previous button
end

hook.Add("OnMapLogicInitialized", "pb_v2_tests", Init)
```

This example will print

```diff
+ [NULL Entity]	just pressed	Entity [1306][func_button]
+ Entity [1306][func_button]	just pressed	Entity [1292][func_button]
```

Pressing the buttons directly from the code does not bring any benefit, it is done to show how the controller works.

> Use a unique name of the hook, it is best to enter part of your map name.

The `controller` argument is the controller entity *map_logic_controller* that calls this hook.
`mapName` is the name of the map for which the controller is trying to initialize the logic.

> Always check the map name to prevent your code create script errors on other maps.

> The `mapName` may differ from the actual current map name if you set the console variable `map_logic_override`.

`button1` и `button2` это объекты **MetaTarget**, а не энтити.
Когда мы вызываем какой-либо метод, **MetaTarget** пытается вызвать его на энтитях, которые он содержит.
Исключение составляют числа, это получение энтити по ее порядковому номеру.

Когда мы пытаемся присвоить новую переменную **MetaTarget**, он воспринимает это как попытку создать новый оутпут.
Поэтому код `button1.OnPressed = function` на самом деле создает оутпут для вложенных энтитей.

Метод `button1:Fire` говорит движку вызвать инпут, однако этот инпут будет вызван после окончания инициализации всей логики контроллера.
Поэтому нам не важно находится ли он до или после объявления оутпутов.
Пожалуйста, воздержитесь от `Entity:Input` - [Entity:Input method behavior](#possible-undefined-behavior).
