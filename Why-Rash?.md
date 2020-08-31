Programming languages tend to fall in two categories: data-oriented and file-oriented. Most languages programmers work with are data-oriented, meaning their primary power is in handling and processing data, but file manipulation can be a little cumbersome. On the other hand, most shells tend to be more file-oriented, meaning their primary power is in handling files and invoking executables. Rash is an attempt to reconcile the two, within reason.

Ruby is an incredibly powerful (albeit slow) language, and it's pretty good at doing almost anything you want, in a more-or-less clean fashion. However, using it as a shell-scripting language, while doable, is still a bit cumbersome. Handling files, traversing the filesystem, and invoking commands in Ruby is relatively easy and clean, but it still requires a not-insignificant amount of boilerplate code to handle it like you might in a shell, and a lot of the time it still ends up using an external shell to get the job done. 

The goal of Rash is to attempt to cleanly eliminate this data-/file-langauge discrepancy, and do so exclusively within Ruby, without relying on outside resources for aid, all while remaining true to the spirits of both Ruby and shell scripting. Simply put, Rash code looks and works like both Ruby and a shell script, with no sh-family dependencies.

If you're concerned about the speed of using Ruby as a shell, remember that a shell doesn't generally need to be quick. Its first job is most often delegating responsibility to executables which will almost certainly dominate the execution time.

---

If you're more wondering why I decided to call it "Rash" of all things, those reasons are twofold. 

First, I wanted a short name that ended in "sh" to imply that it was a shell, and it had to start with "r" because of Ruby. That left my options at "rosh", "rish", "resh", "rush", and "rash". The first three just weren't options because they aren't punny enough for a programming name. That leaves "rush", and "rash". Unfortunately, "rush" is already a thing, which basically does this, but not the way I want it to, and it doesn't seem to have multi-line support. That said, it also hasn't been touched in 8 years (at the time of writing), so I don't feel bad about muscling in on that conceptual territory, I just can't take the name. That leaves "rash".

Second, "rash" is an awful name for a piece of software. Naturally, I fell in love with it immediately. Also, the project was originally supposed to basically be Ruby, but with built-in support for Bash syntax and functions, so naming it Rash only made sense. That plan fell apart *very* quickly, but not quickly enough for me to not make a habit of calling it "Rash".