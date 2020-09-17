When working with a filesystem interactively, you can view the nested structure of directories as scoped, similar to programming languages. With that view, you can treat them almost exactly the same, including defining local methods and variables that aren't accessible outside of their scope.

## What is Directory Scope?
Directory Scope is the idea that any given directory can have methods and values associated with it that are only available when a shell/program is running inside of that directory, including its children. This is somewhat similar to the idea of a class in Object-Oriented design, with methods and instance variables.

This can be useful for relatively securely writing code that should only be executed with the context of a given location in the filesystem. Examples of this are a project skeleton generator for a specific language in a specific location; a web api script that only interacts with a specific endpoint; or a build script specific to the project (though this can be done more effectively with other tools). Most often it can be used to simplify repetitive commands to a single name that might not have enough context to be understandable anywhere else. For example, `get` is a worthless name in global scope or anything that can be accessed from global scope. However, with the context of the local scope, it can be unambiguously used for accessing a specific web api. 

## Directory Scope in Rash
Directory scope exists as an extension to Rash that is not enabled by default, for security reasons. If you want to enable this functionality, add the following line to the top of your `.rashrc`:
```ruby
require "rash/ext/filesystem"
```
Be aware that doing this completely resets the runtime state of Rash, so you probably what to do this before everything else.

Scope availability of methods and variables is handled automatically by Rash, so unless you need special restrictions on a value, outside of normal behaviour or [locked behaviour](#Locking), you don't need to do anything else than define the method or variable.

### Local Methods
Local methods are functions that are only accessible within the directory scope they are declared in. You can create a local method by calling `Environment#local_def`, and passing it a name and a block that defines its identity and functionality. If you give it the same name as an existing method, the new method will override the old one in the current scope.

To check the availability of a local method, you can call `Environment#local_method?`, and pass it the name of the method. A local method is available in the current scope if it was defined in the current scope, or if it was defined in a parent scope and is not locked.

To see the currently available local methods, you can call `Environment#local_methods`, which returns an array of symbols containing the names of all local methods visible to the current scope.

To delete a method that was defined in the current scope, you can call `Environment#local_undef` and give it the name of the method. This undefines the method in the current scope. Note that if the method is inherited from a parent scope, `local_undef` has no effect. Using this is generally unnecessary, as Rash handles scoping automatically. If you need to restrict a method to a single directory, use [locking](#Locking) instead.

Calling a local method is as simple as writing the name like any other command, or, if the name is not a valid Ruby identifier, using the `cmd` command. You can pass it arguments just like any other command.

#### Explicit `return`
In many cases, Ruby's implicit return is sufficient for returning a value from a local method. However, if you absolutely need use `return` for some kind of flow control, you *must* use a `lambda` that you pass in. This behaviour is illustrated like so:
```ruby
# Defines :hello, but throws a LocalJumpError every time it's called
$env.local_def(:hello) {|name| return "Hello, #{name}!"}

# This works as expected
$env.local_def(:hello, &lambda {|name| return "Hello, #{name}!"})
```
This requirement is due to semantic differences between default Procs and lambdas; the foremost being that using `return` in a Proc throws a LocalJumpError if called outside its original method, whereas lambdas work as expected. Rash stores local methods as Procs internally, and there's no way to reasonably convert them to lambdas.

Calling `break` instead of `return` allows expected behaviour without explicitly specifying a lambda. Passing a value to `break` in a block has the same effect as `return` in a normal method.

### Local Variables
Local variables in Rash are very similar to local variables in programming: they're only available within the current scope or lower, and they can be affected within every scope they're visible in. The exception is [locked local variables](#Locking). A local variable is defined by calling `Environment#local_var` and passing it a name and a value. The variable is given the name and assigned the value, and the value is returned. This is also how you reassign local variables. If you modify a variable that was declared in a parent scope, that variable will be modified, and a new variable will not be created in the current scope. As such, name shadowing is not possible; this is intentional.

To access a local variable, call `local_var`, but pass in the variable's name. Note that, due to a limitation of implementation, a local variable can't legitimately have a value of `nil`. If you try to give it the value `nil`, you'll simply retrieve the current value. If a call to `local_var` does return `nil`, that means the variable is not visible to the current scope. Note that unlike local methods, this is the only way to access local variables. If you need the value, but don't want it to repeat the code often, you can store the result of `local_var` in a Ruby variable and use that directly. You can think of `local_var` as something like a database query in that regard.

On top of `local_var` returning `nil` if the variable doesn't exist in the current scope, you can call `Environment#local_var?` to check if the variable exists in the current scope. This is generally preferable to the former method, as the intention is clearer.

To get a list of the currently available local variables, you can call `Environment#local_vars`, which returns an array of symbols containing the names of the local variables visible to the current scope.

### Locking
Something that's been mentioned a few times, but not explained, is the concept of "locking". A locked local name is one that's restricted to the current scope, and isn't inherited by any nested scopes. That is, if you define a locked name and then enter a subdirectory, that name won't be available to that directory. If a method or variable is only used, or can only be reasonably used in the directory where it's defined, then that name is a good candidate for being locked.

You can lock a name by passing the keyword argument `locked` to that name's creation method (`local_var` or `local_def`), and giving it a truthy value, like so:
```ruby
$env.local_def(:say, locked: true) do |*name|
  puts name.join(" ")
end
```

Note that once a name is locked, it can't be unlocked. This may change in the future if there's reasonable need.

### `.rashrc.local`
In order to facilitate automation of directory scope, Rash looks for and `load`s a file called `.rashrc.local` when it enters a directory. This is just a Rash file, like the global `.rashrc`, and you can use it for whatever you like. Its purpose though is for the management of local methods and variables. The file is loaded in the directory it's located in, so you can create local methods and variables for the directory scope you're entering.