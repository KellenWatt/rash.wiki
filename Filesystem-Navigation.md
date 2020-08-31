Every reasonable shell requires some way to navigate its environment. Most often this is the filesystem.

Rash's navigation mechanism is fairly simple, and similar to other shell environments. It uses the `cd` command, which takes the name of the destination directory. In Rash, the argument to `cd` can be anything that responds to a `to_s` method and returns a valid directory path. This also can be a `File` or `Dir` object, as long as it represents a valid directory. If no argument is given, `cd` will default to the user's `$HOME` directory. Also note that `cd`, or more precisely, `$env.chdir` sets `$OLDPWD` appropriately.

Of note is that this filesystem navigation does play a part in local methods but ostensibly functions the same, with a little extra going on in the background.

---

Rash does not support a directory stack at this time, but this is in low-priority consideration for future updates.