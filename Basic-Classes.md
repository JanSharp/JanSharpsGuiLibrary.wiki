The Basic Classes are [``GuiClass``](https://github.com/JanSharp/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclass)es for every type of [``LuaGuiElement``](https://lua-api.factorio.com/latest/LuaGuiElement.html).

Every class has the following:
* class_name: the exact same name as the [``LuaGuiElement``](https://lua-api.factorio.com/latest/LuaGuiElement.html)'s type
* [create function](https://github.com/JanSharp/Jan1i3sGuiLibrary/wiki/Basic-classes#create-function)
* [Event Handlers](https://github.com/JanSharp/Jan1i3sGuiLibrary/wiki/Basic-classes#event-handlers)

## create function
Takes 2 parameters:
1. data
2. passed_data

* both can be ``nil``
* if data is nil, it will be set to an empty table (``{}``)
* ``data.type`` will be set to the respective type (``class_name``)
* ``return data, passed_data``


## Event Handlers
Every class has event handlers registered for every event relevant to it's type (see [``basic-class-event-map.lua``](https://github.com/JanSharp/Jan1i3sGuiLibrary/blob/master/basic-class-event-map.lua)). Upon creation of a [``GuiClassInst``](https://github.com/JanSharp/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst) it will look for a function on the ``passed_parent`` with the name ``event_name .. "_" .. (inst.name_for_events or inst.name)`` and will only subscribe an event handler if that function exists (using ``event_condition``s).

Then, once an event fires, the respective function on the ``passed_parent`` will be called with the following arguments:
1. ``passed_parent``: the ``passed_parent`` itself
2. ``self``/``inst``: the inst of the basic class
3. ``event``: the data received from the api