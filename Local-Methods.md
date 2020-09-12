Local methods are a concept that is, to my knowledge, unique to Rash (and my other project, [`cd++`](https://github.com/KellenWatt/cdplusplus)). The basic idea is that they are methods that functionally only exist within a certain directory and are otherwise "impossible" to access.

## What Are Local Methods?
In programming, a common concept is "encapsulation", or hiding data and functions from the rest of the world. This is the idea behind local methods. You can think of a directory as a struct or class that has its own unique properties, primarily its name and location. If this is the case, then it would make sense to be able to define methods for this "Directory" class, ones that are only accessible within the context of the that directory. This is the primary motivation behind local methods.

Most of the time, executables and shell functions have to have some sort of specific name because otherwise they run the risk of overriding or being overridden by another name on the system. And even if there isn't a naming collision, if the name isn't specific enough, then it could be anything. There are no common tools called `get`, `submit` or `build` because they could mean anything, and there's no context for them. Usually these types of commands have some sort of context by way of being arguments for an executable, like `go get`, [`exercism submit`](https://exercism.io/), or `gem build`. 

Local methods though, by nature of their existence or non-existence based on filesystem location, *have a context* where you can use generic names that won't create conflict with the rest of the system. For example, you could have a local function for a web project called `build` or  `launch` which builds your project and launches the server automatically. Neither of those names are good or descriptive in the general case, but their intention is clear within the context of the project. Furthermore, those specific functions aren't readily accessible outside of the project, so there's no meaningful risk of naming conflicts. This is especially true since, by nature of the shell only having a single working directory, only one set of functions can exist at any given time. If you leave their directory, those functions no longer meaningfully exist.

## In Rash
Local methods exist as an extension to Rash that is not enabled by default. To enable them, add the following line to the top of your `.rashrc`:
```ruby
require "rash/ext/filesystem"
```
Be aware that doing this completely resets the runtime state of your `Environment`, so you want to probably do this first.

### Managing Local Methods
You can create a local method by calling `Environment#local_def`, and providing it a Symbol or String containing the method name, and a block containing the function body. This function will be added to the environment strictly within the current working directory and its children.

You can clear a local method by calling `Environment#local_undef` in a directory where it is defined, giving it the method name as a String or Symbol. This clears the method in **only** the current working directory. Local method availability is handled automatically by Rash, so using `local_undef` is generally discouraged without a good reason.

To check if a local method exists in the current working directory, you can call `Environment#local_method?`, giving it a Symbol or String containing the method name.

Calling a local method is the same as invoking any other kind of method, by just calling like a function. Rash automatically checks if the method is in-scope.

### Locked Local Methods
A local method is considered "locked" if it's only accessible within the current directory, but it isn't available to its children. To lock a local method, you can specify the keyword parameter `locked` as truthy` in `Environment#local_def`.

### `.rashrc.local`
In order to facilitate automation of local method management, Rash looks for and sources a file called `.rashrc.local` when it enters a directory. This is just a Rash file, just like the global `.rashrc`, and you can use it for whatever you like. Its intention though is for the management of local methods. The file is loaded in the directory it's located in, so you can create local methods for the directory you're entering.