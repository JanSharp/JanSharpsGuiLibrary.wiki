# Functions
* [create(parent_element, class_name, name, ...) -> inst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#create): creates a new ``GuiClassInst`` as a child of the given ``LuaGuiElement`` parent_element
* [add_child(parent, class_name, name, ...) -> inst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#add_child): creates a new ``GuiClassInst`` as a child of the given ``LuaGuiInst`` parent
* [add_child_definition(parent, child) -> inst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#add_child_definition): creates a new ``GuiClassInst`` as a child of the given ``LuaGuiInst`` parent
* [add_children(parent, children)](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#add_children): calls [add_child_definition](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#add_child_definition) for each ``GuiClassInstChildDefinition`` in children
* [destroy(inst)](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#destroy): destroys inst and all of it's children
* [got_destroyed(inst)](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#got_destroyed): does the same as [destroy](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#destroy), but you should use this instead when you would like to mark an inst as being destroyed because it's ``LuaGuiElement`` got invalidated
* [register_class(class)](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#register_class): registers a class, making it available to be created and added as ``GuiClassInst``s
* [register_classes(classes)](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#register_classes): calls [register_class](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Gui-Handler#register_class) for each ``GuiClassDefinition`` in classes


## create

#### Signature
create(parent_element : [``LuaGuiElement``](https://lua-api.factorio.com/latest/LuaGuiElement.html), class_name : ``string``, name : ``nil | string``, ... : ``any``) -> [``GuiClassInst``](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)

#### Parameters
* **parent_element**: The parent of the created [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)'s ``elem``
* **class_name**: The ``class_name`` of the [GuiClass](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclass) used to create the [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)
* **name**: The ``name`` of the created [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)
* **...**: Parameters which will get passed to the [GuiClass](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclass).create(...) function

#### Returns
A new [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst).


## add_child

#### Signature
add_child(parent : [``GuiClassInst``](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst), class_name: ``string``, name : ``nil | string``, ... : ``any``) -> [``GuiClassInst``](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)

#### Parameters
* **parent**: The parent of the created [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst) (the ``inst.parent`` is ``parent`` and the ``inst.elem``'s parent is ``parent.elem``)
* **class_name**: The ``class_name`` of the [GuiClass](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclass) used to create the [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)
* **name**: The ``name`` of the created [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst)
* **...**: Parameters which will get passed to the [GuiClass](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclass).create(...) function

#### Returns
A new [GuiClassInst](https://github.com/jan1i3/Jan1i3sGuiLibrary/wiki/Data-Structures#guiclassinst).


## add_child_definition


## add_children


## destroy


## got_destroyed


## register_class


## register_classes
