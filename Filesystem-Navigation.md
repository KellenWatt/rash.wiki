Every reasonable shell requires some way to navigate its environment. Most often this is the filesystem.

Rash's navigation mechanism is fairly simple, and similar to other shell environments. It uses the `cd` command, which takes the name of the destination directory. In Rash, the argument to `cd` can be anything that responds to a `to_s` method and returns a valid directory path. This also can be a `File` or `Dir` object, as long as it represents a valid directory. If no argument is given, `cd` will default to the user's `$HOME` directory. Also note that `cd`, or more precisely, `Environment#chdir` sets `$OLDPWD` and `$PWD` appropriately.

Of note is that this filesystem navigation does play a part in local methods but ostensibly functions the same, with a little extra going on in the background.

### The Directory Stack
Rash has a feature known as the directory stack, which acts as a selective history of which directories have been visited. Specifically, those directories are the ones visited using `pushd`. To go back to the most recent directory pushed, you call `popd`. To see what the current directory stack is, you can call `Environment#dirs`, which gives you the directory stack as an array.

Note that this is implemented using `Environment#chdir`, so it's compatible with extensions that modify that function.

As an interesting note, the array that `Environment#dirs` returns is not a duplicate, meaning it's possible to directly manipulate the directory stack outside of the provided functions. This isn't generally encouraged, but it could theoretically be useful.