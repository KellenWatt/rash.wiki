The `Environment` class is the heart and soul of Rash. Any actions that involve some sort of environmental change or requires any kind of environmental information end up going through the `Environment` instance. A global instance is provided by the library, named `$env`.

### Environmental Variables
A classic part of a shell is the concept of environmental variables. In Ruby, the normal way of accessing these is using the `ENV` class, which behaves ostensibly like a Hash. In Rash, this is prettified slightly by allowing you to access environmental variables through `Environment`. This works by calling methods on it like you would a getter method in any other class. The same goes for setters. Take a look at the following example to see how it works.
```ruby
# Vanilla Ruby
ENV["SOME_VARIABLE"] = "a value"
puts ENV["SOME_VARIABLE"]

# Rash 
$env.SOME_VARIABLE = "a value"
puts $env.SOME_VARIABLE
```
Two important notes:
1. The Ruby and Rash versions are equivalent and interchangeable. They both ultimately read from and write to `ENV`.
2. The `$env` accessors are case-insensitive, so `$env.PATH`, `$env.Path`, and `$env.path` are all the same. For setters, the variable is assigned to `ENV` using ALL_CAPS, converting as required. This is primarily to ensure consistency in variable storage practices.

### .rashrc
Like other shells, you can create a file that is run once per instance during shell initialization. In the tradition of other kinds of shells, this file is called ".rashrc", and it's located in the `$HOME` directory. You can put whatever code you want in this file to initialize the environment.

Common snippets you can include `.rashrc` are:
- including extension libraries
- setting the shell type and prompt (currently only IRB)
    - For IRB, this doesn't strictly work anywhere else.
- creating aliases
- defining global functions (including pseudo-aliases for `cd` and `which`)

### Sourcing Script Files
Similar to other shells, you can load a file directly into the environment instead of running it in a subshell. This applies to both `.rb` and `.rh` files, as well as anything else that contains Rash-compatible code. IRB has a `source` function, which does this, but it prints it all to the terminal at the same time. The preferable option is to use Ruby's `load` which runs the code in the file in the current context. Note that you shouldn't use `require`, as this logs files that it's seen and doesn't reload them, even if they've changed.

#### sh Script Sourcing
In order to maintain a tiny degree of compatibility with existing shells, you can source `.sh` files by calling them with the `sourcesh` function. At present, this sources the code in a subshell, getting the changes in environmental variables and copying them to the current level. No other non-filesystem changes are made at this time. Aliases and functions are not translated.

Using this is deprecated (yes, even though I just wrote it). It probably won't be removed, but don't rely on it if you don't have to. In reality, I might write a direct Bash translator for Rash, so this will probably no longer be required. It will be quite a while before that happens though.