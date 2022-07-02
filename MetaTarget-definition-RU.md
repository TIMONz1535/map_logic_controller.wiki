This page is available in [English](MetaTarget-definition)

# Get MetaTarget

**MetaTarget** *controller*:GetMetaTarget(**string** name)

**MetaTarget** *controller*:GetMetaTarget(**Entity** ent)

**MetaTarget** *controller*:GetMetaTarget(**table** entities)

Возвращает структуру **MetaTarget**, которая олицетворяет набор энтитей с указанным именем, или переданных энтитей.

> Обратите внимание, что для создания Lua оутпутов имя энтити **targetname** вообще не имеет значения.

Вы можете вызывать эту функцию в любое время, в любом коде, если передаете энтить или список энтитей напрямую.
Иначе, если вы используете имя, вам необходимо гарантировать, что ваш код вызывается внутри хука `OnMapLogicInitialized`.

В противном случае вам нужно будет вручную создать кеш имен с помощью `controller:CacheEntNames()` и потом очистить его `controller.cache = nil`.
Для единичного использования лучше вызвать `controller:GetMetaTarget(ents.FindByName(name))`.

### Arguments

> **string** name; **Entity** ent; **table** entities
* Имя энтити **targetname** в Hammer. Также может быть сама **Entity** или список энтитей.

### Returns

> **MetaTarget**
* Последовательная таблица всех найденных энтитей. Таблица имеет определенную мету.

# MetaTarget

Объект, который олицетворяет набор энтитей с указанным именем, и предоставляет быстрый доступ.
Эта структура последовательно хранит в себе энтити.
Поэтому вы можете получить энтить напрямую через `target[i]`.
Если на карте нет энтитей с таким именем, то таблица пустая `#target == 0`, а вызов `IsValid(target)` вернет `false`.

Когда мы вызываем какой-либо метод на этом объекте, **MetaTarget** пересылает этот вызов на вложенные энтити, за исключением чисел.
Числовой ключ - это получение энтити по ее порядковому номеру.

> Обратите внимание, что **MetaTarget** не возвращает результат вызова методов, потому что вы пытаетесь получить значение от разных энтитей. Вам необходимо явно обращаться к энтити `local pos = target[1]:GetPos()`.

Когда мы пытаемся присвоить новую переменную **MetaTarget**, он воспринимает это как попытку создать новый оутпут.
Поэтому код `target.OnPressed = function() end` на самом деле создает оутпут для вложенных энтитей. В объект **MetaTarget** нельзя добавить переменные без обхода меты, поэтому код `target.myVal = true` является ошибкой, он не сработает как вы ожидаете, а создаст несуществующий оутпут **myVal**. Обойти мету можно с помощью `rawset`.

### Variables

> **string** *MetaTarget*.name
* Имя энтитей, для которых был создан **MetaTarget**. Если использовать энтить или список, то имя может быть пустой строкой. Из списка берется имя первой энтити.

> **Entity** *MetaTarget*.controller
* Энтить контроллера, которой принадлежит этот **MetaTarget**.

> **integer** *MetaTarget*.nextOutputId
* Устанавливает уникальный id оутпута, это позволяет создавать независимые функции обратного вызова. По умолчанию `0`. Используется в [Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods](Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods-RU).

> **number** *MetaTarget*.nextOutputDelay
* Устанавливает значение `delay` для следующего создаваемого оутпута. По умолчанию `0`. Используется в [Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods](Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods-RU).

> **integer** *MetaTarget*.nextOutputRepetitions
* Устанавливает значение `max times to fire` для следующего создаваемого оутпута. По умолчанию `-1`. Используется в [Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods](Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods-RU).

> Пожалуйста воздержитесь от использования переменных **nextOutputId**, **nextOutputDelay**, **nextOutputRepetitions** с **MetaTarget**, поскольку они предназначены для поддержки методов [Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods](Entity.AddOutput-Entity.RemoveOutput-Entity.GetOutputs-methods-RU) и могут быть удалены в будущем [#1911](https://github.com/Facepunch/garrysmod-requests/issues/1911).

### Methods

> **boolean** *MetaTarget*.IsValid()
* Вернет `true` если хоть одна вложенная энтить валидна и валиден контроллер. Вернет `false`, если энтитей не было совсем или все они были удалены, либо удален контроллер.

# Lua outputs

Вы создаете функцию, в качестве названия переменной (ключа) указываете имя оутпута у энтити. Разные энтити имеют разные оутпуты, вам нужно смотреть их названия на [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/Inputs_and_Outputs#Outputs).

```lua
button1.OnPressed = function(ent, activator, value)
	-- use ent instead button1 or button1[1]
	ent:EmitSound("buttons/button24.wav")
end
```

> Будьте осторожны, чтобы не использовать **MetaTarget** внутри обратного вызова оутпута, это заставит вызвать метод для всех вложенных энтитей, вместо того, чтобы вызвать его для той, которая запустила оутпут.

В некоторых случаях движок возвращает **activator** энтить вместо **caller** энтити. Так например если вы для `func_door` создадите оутпут `OnLockedUse`, то **caller** и **activator** будет игрок, это вызовет ошибку - нет способа узнать на какую энтить нажал игрок. **Если вам необходимо решение этой проблемы, создайте Issue, я могу придумать обход такого поведения.**

В некоторых случаях в **activator** вместо игрока будет сама энтить. Так например если вы для `func_door` создадите оутпут `OnOpen` или `OnClose`, то **caller** и **activator** будет эта дверь. Увы, тут я совсем бессилен.

*MetaTarget*.OnOutputName(**Entity** ent, **Entity** activator, **any** value)

### Arguments

> **Entity** ent
* Энтить **caller**, на которой сработал этот оутпут. Поскольку энтитей с одним именем может быть несколько, то функция будет одна на все, поэтому вам нужно использовать эту переменную для обращения к самой энтити.

> **Entity** activator
* Энтить, которая запустила цепочку событий. Если кнопку нажал игрок, то здесь будет энтить игрока. Если вы вручную запустили `button1:Fire("Press")` и не передали аргумент **activator**, то здесь будет **NULL**. В некоторых случаях движок может вернуть туже самую энтить, что и **ent**.

> **any** value
* Если оутпут имеет генерируемый параметр, то это значение передается сюда в виде **string**, **number** или **boolean**. В остальных случаях это будет **nil**.
