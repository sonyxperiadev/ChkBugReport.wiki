[[Home]] > [[What does the bugreport report contain]]

ChkBugReport currently extracts the system, main and kernel logs, and does some processing as well.

# System/Main log

Here is a simple example: http://sonyericssondev.github.com/ChkBugReport/examples/bugreport_aidldeadlock_out/data/f00047.html#ch606

* As a first step, there is a simple coloring, based on the error level. Also the pids are converted to links, so you can find the logging process easily.

TODO: IMG

* Launching of activities are detected and marked with a sidenote:

TODO: IMG

* Also detected exceptions, ANRs are marked in a similar way.
* Create a spam toplist (shows which applications are producing most of the logs): http://sonyericssondev.github.com/ChkBugReport/examples/bugreport_aidldeadlock_out/data/f00048.html#ch667
* Create a log level distribution table, which shows how many log lines of different error levels there are: http://sonyericssondev.github.com/ChkBugReport/examples/bugreport_aidldeadlock_out/data/f00050.html#ch669
* Create memory usage graphs for each process: ![Memory usage of system_server](http://sonyericssondev.github.com/ChkBugReport/examples/bugreport_deadlock_out/data/gc_system_144.png)
