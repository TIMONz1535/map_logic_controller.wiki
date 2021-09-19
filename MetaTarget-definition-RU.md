This page is available in [English](MetaTarget-definition)
***

# Get MetaTarget

**MetaTarget** *controller*:GetMetaTarget(**string** name)

**MetaTarget** *controller*:GetMetaTarget(**Entity** ent)

Возвращает структуру **MetaTarget**, которая олицетворяет набор энтитей с указанным именем.

Вы можете вызывать эту функцию в любое время, в любом коде, если только передаете энтить напрямую.
Иначе, если вы используете имя, вам необходимо гарантировать, что ваш код вызывается внутри хука `OnMapControllerInitialized`.

В противном случае вам нужно будет вручную создать кеш имен с помощью `controller:CacheEntNames()` и потом очистить его `self.cache = nil`.

### Arguments

> **string** name; **Entity** ent
* The mapping name (hammer targetname) of the entity. Also can be a **Entity** itself.

### Returns

> **MetaTarget**
* A table of all found entities

# MetaTarget

Объект, который олицетворяет набор энтитей с указанным именем, и предоставляет быстрый доступ.
Эта структура хранит в себе последовательную таблицу энтитей в `obj.entities`.
Поэтому вы можете получить энтить напрямую через `target[i]` или `target.entities[i]`,
Если на карте нет энтитей с таким именем, то таблица пустая `#target.entities == 0`.

Когда мы вызываем какой-либо метод, **MetaTarget** пытается вызвать его на энтитях, которые он содержит.
Исключение составляют числа, это получение энтити по ее порядковому номеру.

Когда мы пытаемся присвоить новую переменную **MetaTarget**, он воспринимает это как попытку создать новый оутпут.
Поэтому код `button1.OnPressed = function` на самом деле создает оутпут для вложенных энтитей.

> **string** *MetaTarget*.name
* Имя энтитей, для которых был создан **MetaTarget**. Если использовать энтить напрямую, то имя может быть пустая строка.

> **Entity** *MetaTarget*.controller
* Энтить контроллера, которой принадлежит этот **MetaTarget**.

> **table** *MetaTarget*.entities
* Sequential table of entities with specific name. If no names with this name, table will be empty.
