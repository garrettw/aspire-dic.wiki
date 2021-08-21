In my efforts to write a new DIC, it seemed prudent to use [Dice](https://github.com/Level-2/Dice) as a starting point as I have contributed to it previously and understand it well. However, there are a lot of other DIC libraries out there, and they often vary quite a lot in how they work. This is probably a large part of why PSR-11 only specifies two methods that all DICs should be able to agree on.

I intend to use this space to document my research into the paradigms used by other PHP DICs I can find, which will inform my further development of this library. Under each heading I will list the principles underpinning each library and a bit about how it accomplishes them -- along with any opinions I may have about it.

## [Dice](https://github.com/Level-2/Dice)
### Principles
* Fast and small; achieved via memoization and a reduced amount of ideal OOP
* Strictly convention-over-configuration, but everything should be configurable
* Minimal developer interaction should be needed
* Auto-wiring
* Should be easy to learn
* Can be configured in pure PHP alone

### Configuration details
* Defaults to creating new objects each time one is required rather than serving up an existing one, but this can be changed for specific instances
* Passing the DIC object itself into classes is not recommended or specifically supported but can be done

* Custom parameters can be passed to constructors via the configuration or even in the main method call

### My opinions
* Small size and speed come at the expense of readability and good coding practices. It's a trade-off and there truly isn't a way to fully accomplish both goals at once. Dice accomplishes some impressive speed numbers with some unusual, hard-to-follow techniques.
* Feature set is limited in some ways, probably intentionally, but some features from other DICs could be nice to have.
* I have found a limited set of circumstances in which the DIC object might actually need to be passed into objects and can't be avoided. So this could be a useful feature to build in.
* As it stands, Dice can't truly replace all factories -- and it would probably be useful to have some factory functionality built in so that it might can come closer to achieving that goal.


## [Capsule DI](https://github.com/capsulephp/di)

## Aura DI

## Auryn

