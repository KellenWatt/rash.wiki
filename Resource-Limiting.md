Shells often offer access to some form of resource limiting. Rash does so based on [`Process::setrlimit`](https://ruby-doc.org/core-2.7.1/Process.html#method-c-setrlimit).

Within a process, be it the root process or a subshell, you can call `Environemnt#with_limits`, passing it a Hash, with key-value pairs being the options specified for `Process::setrlimit` and their respective value(s). You can also optionally pass it a block.

If you pass it a block, the resource limits take effect in a child process which is run synchronously. The process automatically returns 0 and doesn't run any exit hooks. To alter this behaviour, use `Kernel#exit` within the provided block.

If a block is not passed, the resources of the current process will be limited as specified.