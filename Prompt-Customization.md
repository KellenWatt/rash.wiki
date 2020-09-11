Prompt customization exists as a built-in extension of Rash. To customize your prompt, you need to include the following line at the top of your `.rashrc` file:
```ruby
require "rash/prompt/irb"
```
Note that this specifically mentions IRB. Other Ruby shells are being considered for the future, but at present there's no support for other shells.

### IRB
IRB has 5 settings for the prompt that you can adjust with Rash. They are as follows, with their IRB name in parentheses:
- The standard prompt (PROMPT_I) - appears by default. Set with `Environment#standard_prompt=`.
- The string prompt (PROMPT_S) - appears when you have an unterminated string of any kind. Set with `Environment#string_prompt=`.
- The continuation prompt (PROMPT_C) - appears when your statement isn't syntactically complete, but doesn't contain an unterminated string. Set with `Environment#continued_prompt=`.
- The indent prompt (PROMPT_N) - theoretically appears for indented code, but very rarely actually appears. Set with `Environment#indent_prompt=`.
- The return value header (RETURN) - the message that gets printed out when you code returns. Set with `Environment#return_value_header=`.

See the [IRB documentation](https://ruby-doc.org/stdlib-2.7.1/libdoc/irb/rdoc/IRB.html#module-IRB-label-Customizing+the+IRB+Prompt) for more information on what special symbols you can include. The return value header should be in a format supported by `printf`, with `%s` being the value returned, as printf is what's used for output.

Note that there are other possible values for IRB customization, but these are the ones provided by Rash.

The value provided to each of the prompt functions can be a value that responds to `to_s`, usually a String of some kind, or a lambda or proc that returns a String. The exception is the return value header, which can only take a String. This is a limitation of how IRB is implemented, and thus can't be fixed directly.

The default values are as follows:
```ruby
$env.standard_prompt     = "rash $"
$env.indent_prompt       = "rash%i>"
$env.string_prompt       = "rash%l>"
$env.continued_prompt    = "rash >"
$env.return_value_header = "%s\n"
```

As a final note, `return_value_header=` has no effect outside of `.rashrc`. Again, this is due to how IRB is implemented, so there's no way to directly fix it.