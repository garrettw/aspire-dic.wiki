[auraphp/Aura.Di](https://github.com/auraphp/Aura.Di)

## Features in brief
* Serializable
* Rule inheritance
* Supports rules+inheritance based on traits
* "Services" (multiple instances of a class based on unique names)
* Lazy instances (extensive; lazyNew, lazyGet, lazyGetCall, lazyArray)
* Lazy values (lazyValue, lazyInclude, lazyRequire, lazyCallable, lazy logic)
* Built-in factory injection
* "ResolutionHelper" returns a service, instance, or valid callable if you want to use it as a service locator

## Principles
* Uses a builder object to create container in a two-stage process, avoiding static methods yet allowing programmatic configuration that isn't strictly define-only
* Locks configuration once first instance is retrieved, or when calling a method to lock it
* Set constructor params using name or position

## Configuration details
* Configures constructor params using magic-method array property access
* Auto-wiring is disabled by default but can be optionally enabled

## My opinions
* Contextual injection configuration is far more complex than Dice's way, where you can set different substitutions depending on the nature of the object tree.