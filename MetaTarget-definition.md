Эта страница доступна на [Русском](MetaTarget-definition-RU)

# Get MetaTarget

**MetaTarget** *controller*:GetMetaTarget(**string** name)

**MetaTarget** *controller*:GetMetaTarget(**Entity** ent)

Returns the **MetaTarget** struct, which represents a set of entities with the specified name.

You can call this function at any time, in any code, as long as you pass the entity directly.
Otherwise, if you use a name, you need to ensure that your code is called inside the `OnMapLogicInitialized` hook.

In another way, you will need to manually create a name cache using `controller:CacheEntNames()` and then clear it with `controller.cache = nil`.

### Arguments

> **string** name; **Entity** ent
* The Hammer **targetname** of the entity. Also can be a **Entity** itself.

### Returns

> **MetaTarget**
* A sequential table of all found entities. The table has specific meta.

# MetaTarget

An object that represents a set of entities with the specified name, and provides quick access.
This structure consistently stores the entity in itself.
Therefore, you can get the entity directly via `target[i]`,
If there are no entities with this name on the map, then the table is empty `#target == 0`.

When we call a method on this object, **MetaTarget** forwards this call to the nested entities, excluding numbers.
A numeric key is getting an entity by its ordinal number.

> Note that **MetaTarget** does not return the result of calling methods, because you are trying to get a value from different entities, which one should be returned? To avoid possible errors, you need to explicitly refer to the entity.

When we try to assign a new variable **MetaTarget**, it perceives this as an attempt to create a new output.
Therefore, the code `target.OnPressed = function() end` actually creates an output for nested entities. You cannot add variables to the **MetaTarget** object without bypassing the meta, so the code `target.myVal = true` is an mistake, it will not work as you expect, but will create a non-existent output **myVal**. You can bypass the meta using `rawset`.

### Variables

> **string** *MetaTarget*.name
* The entities name for which **MetaTarget** was created. If you use entity directly, the name can be an empty string.

> **Entity** *MetaTarget*.controller
* The controller entity that this **MetaTarget** belongs to.

# Lua outputs

You create a function, specify the variable name (key) as the output name of the entity. Different entities have different outputs, you need to look at their names on the [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/Inputs_and_Outputs#Outputs).

```lua
button1.OnPressed = function(ent, activator, value)
	-- use ent instead button1[1]
	ent:EmitSound("buttons/button24.wav")
end
```

In some cases, the engine returns **activator** entity instead of **caller** entity. So for example, if you create an `OnLockedUse` output for `func_door`, then **caller** and **activator** will be a player, this will cause an error - there is no way to find which entity the player pressed. **If you need a solution to this problem, create an Issue, I can think of a workaround for this behavior.**

In some cases, the **activator** will have the entity itself instead of the player. So for example, if you create an `OnOpen` or `OnClose` outputs for `func_door`, then **caller** and **activator** will be this door. Alas, I am completely powerless here.

*target*.OnOutputName(**Entity** ent, **Entity** activator, **any** value)

### Arguments

> **Entity** ent
* The **caller** entity, on which this output was triggered. Since there can be several entities with the same name, the function will be one for all, so you need to use this variable to access the entity itself.

> **Entity** activator
* The entity that started the events sequence. If the button was pressed by a player, then the player will be here. If you manually started `button1:Fire("Press")` and didn't pass the **activator** argument, then there will be **NULL**. In some cases, the engine may return the same entity as **ent**.

> **any** value
* If the output has a generated parameter, this value is passed here as **string**, **number** or **boolean**. In all other cases, it will be **nil**.
