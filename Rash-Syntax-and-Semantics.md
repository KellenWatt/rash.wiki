As the Readme says, Rash *is* Ruby, so when you're writing Rash scripts, it uses exactly the same syntax rules as Ruby.

There are two major things you need to be aware of when using Rash: environmental blocks and naming. We'll talk about environmental blocks as they come up since each of them have different effects. However, naming is important to the semantics of Rash, specifically when considering precedence.

### Names
Names are a catch-all term for what you use to call executables, functions, and aliases. Fundamentally, names have [the same rules as Ruby](https://ruby-doc.org/docs/ruby-doc-bundle/Manual/man-1.4/syntax.html#ident) identifiers. In cases where a name is a valid Ruby identifier, it can be called by using like you would any normal function.

In certain situations, namely for aliases and executables, names can potentially contain any character. In order to use these names, they have to be specially sanitized using the `cmd` function, passing a string or symbol as the first argument. Otherwise, it works the same as calling the function with that name, if it were valid.

### Naming Precedence
When resolving a name not scoped by an object or class, the following precedence is observed, in order.

1. Ruby-defined names, including keywords and previously-defined functions.
2. [Local methods](https://github.com/KellenWatt/rash/wiki/Local-Methods), if they are enabled.
3. Aliases defined with `Environment`.
4. Executable files in `$PATH`.