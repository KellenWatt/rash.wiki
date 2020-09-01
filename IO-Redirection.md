A fundamental feature of most shells, and one that specifically makes handling files easy is I/O redirection. This is the ability to replace a standard stream with some other source/destination. In Ruby, this is often done with `File.open`, `IO#popen`, or some flavor of the latter. Rash attempts to simplify the process by instead altering the environment that code executes in to accomplish the redirection.

Rash offers manipulations for each of the three primary IO streams, Standard Input (STDIN), Standard Output (STDOUT), and Standard Error (STDERR).

#### Fundamental Redirections
The three fundamental manipulations methods are:
- `#with_stdin_as`
- `#with_stdout_as`
- `#with_stderr_as`

Each of these can take a single argument, though this is optional. This value can be a string containing a file name, a symbol abbreviation for another stream of similar type (input or output), or an `IO` object, including a `File` object or one of the other standard streams. Note that if you pass a `File` or a non-standard-stream `IO` object, that stream is closed when the redirection ends.

The valid symbol abbreviations for output streams are `:out` and `:err`. These will resolve to their respective streams. The input stream only takes `:in`, specifying itself. This is mostly for API consistency, not usefulness.

If no option is provided, then the stream is set to its default value. For example, if you call `with_stdout_as`, with no argument, it sets the stream to the default `STDOUT`. This can be useful for resetting the stream to its default value, though it's encouraged to call the respective reset function instead (e.g. for standard out, it's `Environment#reset_stdout`). If the stream is already set to its default value, this is effectively a no-op.

In any case for output streams, all involved streams are flushed before they're closed and/or redirected.


#### Compound Redirections
There are three additional methods you can use with similar semantics, but no default arguments, or no arguments at all.
- `#with_stdout_as_stderr`
- `#with_stderr_as_stdout`
- `#with_all_out_as` (takes a single argument, similar to above)

The first two are fairly self-explanatory, redirecting the streams as their names imply. The only important thing to note here is that if the first stream is being redirected to another stream that has already been redirected, the former stream will redirect to whatever the latter stream has been redirected to. As an example, if standard output has been redirected to "file.out", and you call `with_stderr_as_stdout`, standard error will also be redirected to "file.out". In this case, to instead redirect standard error to true standard output, use `with_stderr_as(:out)`.

The third method redirects all output streams to whatever value is provided. All values that are valid for redirecting output streams are valid as the argument here. There is no default value for the output stream, so an argument always needs to be given.

### Block vs Non-block Forms
Something not mentioned before now is that all of these methods can optionally take a block. If a block is provided, then the streams are redirected for the lifetime of that block, with any files and non-standard streams being closed after the block is terminated. This is a good for when you only want to temporarily redirect a stream, as is often the case. This is the recommended way to use redirection functions, since it minimizes the side effects on the surrounding scope and automatically handles stream changes.

When a block isn't provided, each method redirects its respective stream as specified on a global level. This redirection lasts until the stream is redirected again, either when it is reset using the "reset" family of methods in `Environment` or by calling the respective stream's redirection function without any arguments. The former method is highly encouraged, as the intention is significantly clearer.