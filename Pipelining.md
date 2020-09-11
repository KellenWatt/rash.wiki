Pipelining is the idea of chaining commands together such that their inputs and outputs are connected. The two primary approaches to this are synchronous and asynchronous. Rash automatically does the latter, with no support currently for the former, though that might change in the future.

Bash and related shells achieve pipelining by using the `|` syntactical construct. For a lot of reasons, this isn't readily possible in Rash, so the next-best syntactical construct is blocks. Conveniently, this is also more idiomatic Ruby.

Pipelining can be done in Rash by calling the `in_pipeline` method, which only takes a block and gives it no arguments. Within this block, all system commands are put into a pipeline, getting input from the previous command and and outputting to the next command. The initial command takes its input from `$stdin`, whatever that might be. The final command is printed to `$stdout`, whatever that is, when the command finishes. At present, output will only be gathered when the command finishes, so long-running or continuously-printing commands should not be used to terminate pipelines if the live output matters. This is a limitation of the current implementation of Rash, and can't be readily fixed.

Note that commands are evaluated in order of processing. Generally, this implies line-by-line pipelining, but in cases where the return value of `system` is used, the commands are evaluated in Ruby-standard order. That is, arguments to functions are evaluated, then the function is evaluated. This situation will rarely be useful, if ever, but it's important to be aware of the distinction. Pipelined commands always evaluate to `nil`, since they are launched asynchronously.

As a minor aside, you can check if the environment is currently implicitly pipelining by calling `Environment#pipelined?`. This would most often be useful for passing a proc that was previously constructed and may or may not be pipelined. You could use `Environment#pipelined?` to selectively execute code based on whether or not the environment is pipelining. 

#### Examples
The following example will print result in "10" being printed.
```ruby
in_pipeline do
  echo "(4+1)*2"
  bc              # "basic calculator"
  cat             # effectively acts as a no-op in a pipeline, assuming standard `cat`
end
```

This next example illustrates that Ruby "built-in" methods don't automatically interact with pipelines.
```ruby
in_pipeline do
  echo 4
  a = gets.to_i    # This will get input from the user, instead of the previous command
  puts "#{a+1}*2"  # modifies the user's input, not the pipeline.
  bc
end
```
If the built-in methods were in the pipeline, this would end up printing "10". Instead, assuming the user enters something like "8", it will print "9*2" and "5". This isn't necessarily what we wanted, though it can be useful.

### Using Ruby Code
Since Rash is designed around the idea of integrating Ruby into a shell, it would be really useful to be able to inject Ruby-native code into the pipeline. The way to do this is to use the `Environment#as_pipe_command` method within a pipeline block, which runs the code in a Rash subshell, inheriting the current environment. In this subshell, `$stdin` is set to the output of the previous command, or actual `$stdin` if there is no previous pipe, and `$stdout` is piped to the next command.

As a note, commands are not automatically pipelined within the subshell, and they operate as they would in a normal Rash script. System commands evaluate as they normally would, and input and output is not implicitly pipelined. You can establish a pipeline within the subshell by using `in_pipeline`, but this will generally be redundant, and you should instead include those inner commands in the outer pipeline.

Similar to `in_pipeline`, `Environment#as_pipe_command` returns `nil`.

#### Example
In the previous example, we wanted to print "10" once. Instead, we got multiple outputs, neither of which was "10". The following example achieves that result by injecting Ruby code.
```ruby
in_pipeline do
  echo 4
  $env.as_pipe_command do
    a = gets.to_i          # a = 4
    puts "#{a+1}*2"        # outputs "5*2"
  end
  bc
end
```
This will now output "10", as expected. By wrapping the Ruby code in a pipelined subshell, it can interact with the adjacent commands in the pipeline, without having to explicitly write a separate function or external script. This can be useful for pre- or post-processing data or for injecting some kind of logging into pipeline, as a few examples.

### Synchronous Pipelining
Sometimes it's necessary to limit the number of processes in a shell. In cases like this, running a pipeline synchronously can be beneficial. To run a pipeline synchronously, all you need to do is give `in_pipeline` the keyword argument `async` and make it falsey. The rest is handled automatically. 

An important thing to remember with synchronous pipelining is that since the pipeline commands are run individually and in order, instead of all at once, infinite commands or pipe command blocks will cause the program to run and hang forever. This is because of the pipeline's synchronous nature, and is unavoidable.

### Changing Input and Output
Sometimes, it's useful to start a pipeline with some other input than STDIN, or to print to something other than STDOUT. This can be achieved by wrapping the pipeline block in a [redirection block](https://github.com/KellenWatt/rash/wiki/IO-Redirection), or otherwise redirecting the input/output beforehand. It's really that simple. Make sure you do this on the outside of the pipeline block, as wrapping a redirection block in a pipeline block is undefined behaviour. Most likely, it would only impact non-subshelled Ruby methods, but nothing in the pipeline, which is probably not what you want. 

### `$stderr` in a Pipeline
Something that hasn't been talked about in all this is what happens with `$stderr`. This is mostly because it's largely unaffected by pipelining. The one case where it is affected though is if `$stderr` points to the same stream as `$stdout` when the pipeline starts. In this case, the standard error output of a piped command is redirected along the pipeline with standard output.

### Interacting With `capture`
`capture` does not interact with the pipelining. In face, it explicitly forbids code that is within a capture block from being pipelined by the outside environment. This decision is based on the idea that captured output is redirected with higher precedence than any other redirection/pipelining, and thus prevents any attempt at such. Additionally, allowing this would make interactions significantly more complex and thus non-intuitive. Instead, think of a command or blocks run with `capture` as being a function that returns a value, not as a piece of code that prints output.