[jshannon63/cobalt](https://github.com/jshannon63/cobalt)

## Features in brief
* Auto-wiring
* PSR-11 compliant
* ArrayAccess
* Inject existing instances into container
* Can share all instances via container instantiation configuration
* Substitutions ("bindings" here); supports closures as a delegation


## Principles
* Fast and small

## Configuration details

## My opinions
* The "binding" language here is confusing, because there are methods (resolve and make) that talk about checking for bindings which apparently `get()` doesn't do. I guess it's talking about cached shared instances? Or is it talking about definition rules?