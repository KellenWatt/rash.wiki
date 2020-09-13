Arbitrary execution refers to running system executables, like `ls` or `ruby`. This is "arbitrary" because Rash doesn't strictly need to know about the an executable prior to invoking it.

When you want to run an executable that is in `$PATH`, and that executable's name is composed of Ruby-valid identifier characters, you can call the executable like you would any other non-scoped function. The arguments that you would normally provide to the command are taken as arguments to that function. Your arguments can be anything that responds to `to_s`, though if it requires formatting, escaping, or globbing, you must do this yourself. As a special exception, you can pass an array as an argument, and it will be flattened, somewhat similar to Bash globbing. Note that arrays will only be flattened by one level, so if you have nested arrays, the inner arrays will not be flattened.

Note that `cd`, `pushd`, `popd` and `which` are implemented as Ruby functions, and thus aren't affected by this.

#### Examples:
```Ruby
# Bash: ls --color=auto -al
# Rash:
ls "--color=auto", "-al"

# Bash: ls *.rb
# Rash:
ls Dir["*.rb"]

# Bash: git add file.txt
# Rash:
git :add, "file.txt"

```

### Non-standard Names
Non-standard names are those that are not valid Ruby identifiers. Most often these are names with dashes ("-") in them, as this is a common idiom for concatenating words on *nix systems, but this applies to any category of character, including whitespace. To call non-standard names, use the `cmd` command, passing the name as either a `String` or `Symbol`. 

Note that this works for any kind of name you can specify, but since you have control over the names of methods, local methods (if using), and aliases, it's encouraged that you only use `cmd` for executables. Instead, for anything else, give them Ruby-standard identifier names. This just makes everybody's lives easier.

### Local Executables
For executables that aren't located in `$PATH`, there is the `run` method. By passing a filename to it as a string or symbol, you can use it to call local executables (not to be confused with [local methods](https://github.com/KellenWatt/rash/wiki/Local-Methods)). For example, if you have an executable in the current directory that isn't in `$PATH` called `myexec`, you can call this by running `run :myexec`. If there are any arguments to the the executable, they can be passed to `run` as arguments after the executable name. Arguments to `run` are handled as in normal commands, or with `cmd`. In fact, `cmd` and `run`, except for having different rules for name resolution, have nearly the same behaviour and appearance.

### Superuser Blocks
Sometimes, you want to execute multiple statements as a privileged user (i.e. use `sudo` for multiple commands). Instead of writing `sudo` multiple times, you can instead use the `as_superuser` function, which, when given a block, prepends `sudo` to all commands run inside that block. Since it just prepends `sudo`, no abnormal permissions are granted, and it behaves as such. If one command fails or permission is denied, the next command is run, however correct.

Currently, this feature is implemented in a very hacky manner, so relying on specific behaviour from it is unreliable at best. Also, it goes without saying that one shouldn't escalate permissions any more than absolutely necessary, so this feature should be used sparingly.

