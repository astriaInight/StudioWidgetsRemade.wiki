# Use
```lua
ui:SetPlugin(plugin)
```

# What is this?
This gives the module access to the plugin instance; therefore, allowing the creation of plugin windows and widgets.
This MUST be run before using `ui:Window()` or anything else that uses the plugin instance.