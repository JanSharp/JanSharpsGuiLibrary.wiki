# GuiClassInstDefinition
This defines a ``GuiClassInst``. In the end this will get converted to a ``GuiClassInst``.

```lua
{
  type = string, -- see basic-class-names.lua

  children = {
    GuiClassInstChildDefinition,
    ...
    -- before LuaGuiElement.add(...) get's called, this table will be removed from the GuiClassInstDefinition
    -- this is to make dealing with circular references easier (basically don't worry about them inside children).
    -- afterwards, for every item add_child_table(parent, child) will be called
    -- where parent = inst
    -- and child = the respective GuiClassInstChildDefinition
  },

  elem_mods = {
    [string] = any, -- after the inst.elem has been created, for every
    ... -- item in this list inst.elem[key] = value will be executed
  },
  style_mods = {
    [string] = any, -- just like elem_mods, but for inst.elem.style
    ...
  },

  [any] = any,
  ...
  -- this table will be passed to the LuaGuiElement.add(...) function
  -- so any parameters dependent on the type will be used by the api
  -- every other key-value pair will also persist in the GuiClassInst
}
```

# GuiClassInstChildDefinition
This defines a child of an inst