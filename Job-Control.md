Job control is the concept of controlling processes beyond the main Rash session. As of writing (version 0.1.3), job control in Rash is minimal, facilitating job creation and trivial monitoring, and leaving the rest to the [`Process` module](https://ruby-doc.org/core-2.7.1/Process.html).

Rash offers two forms of job control, launching and monitoring. To launch a process, use `#as_background`, which forks the current process and runs whatever code is in the block you provide, whether native Ruby code or Rash name resolutions. Note that, unlike some other Rash methods, providing a block as not optional. This is mostly because having a non-block form can only lead to irresponsible code and unnecessarily complicated logistics. `as_background` returns the PID of the launched process, which you can then use in whatever way(s) necessary. 

Note that processes are all detached automatically, so calling `Process::wait` or related isn't necessary. Additionally, all Processes have an implicit `Kernel#exit!` called afterward, with a return code of 0. If this isn't the desired behaviour, you will need to specify that in your block.

For monitoring, there's `Environment#jobs`. This simply returns an array of the PIDs of all currently active child processes. Once a process has exited, it's removed from this list.

All other process manipulation can be performed by invoking the `Process` module. Rash does not provide any sort of proxy API for this, as that would pollute the `Environment` and/or global namespaces for no real benefit.