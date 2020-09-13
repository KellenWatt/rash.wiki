Aliasing is the concept of using a name to represent a more complex command, usually something related to that name. These names can be anything, but it's generally easiest to use Ruby-valid identifiers.

### Alias Creation
To create an alias, use the `Environment#make_alias` method, with the first argument being the name of the alias, and the second being a string containing the command and arguments to be substituted when the alias is called.

#### Examples
```ruby
# Alias: ls for "ls -a"
$env.make_alias :ls, "ls -a" # Typing "ls" will expand to "ls -a"
```
Definitions can even be recursive, though no two aliases can have the same name.
```ruby
$env.make_alias :ls, "ls --color=auto"
$env.make_alias :ll, "ls -l"
ll # will be expanded to ls --color=auto -l
```

Of note is that `cd`, `pushd`, `popd`, and `which` cannot be aliased, as they are built-in functions. If you want to alias them, you need to define a method, local or global, that calls them. Likewise, an alias that has either of those names won't be resolved as expected because of name resolution precedence.

#### Clearing an Alias
You can clear an alias by calling `Environment#clear_alias`, giving it the alias name.

#### Checking for an Alias
You can test if an alias exists by calling `Environment#alias?`, giving it the alias name. 


### Non-aliasing Methods
Sometimes, it's useful to to disable aliasing in order to directly access executables. To this end, you can use the `Environment#without_aliasing` function. If you provide it with a block, every name inside that would resolve to an alias will resolve to an executable command. If you don't provide a block, then the global environment will be affected, and aliasing will be ignored until re-enabled by `Environment#with_aliasing`.

`Environment#with_aliasing` works the same as `#without_aliasing`, but exactly opposite. If aliasing is globally disabled, it will enable it, either temporarily if given a block, or globally otherwise. 

Aliasing is enabled by default.