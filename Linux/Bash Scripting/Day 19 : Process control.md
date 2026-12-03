# What is a Process

When we run a script or anything for that matter, the kernel creates a process: a running program with its own memory space, a PID, an environment, open file descriptors, and a state.

```bash
ps -e -o pid,ppid,user,stat,etime,args | head
```

- PID — process ID
- PPID — parent's PID. Every process is spawned by another. If a parent dies first, the child is re-parented to PID 1.
- STAT — one-letter state code, the important ones:
    - R — running/on the run queue
    - S — interruptible sleep (waiting for an event, wakes on
  signals) — most daemons
    - D — uninterruptible sleep, stuck inside a syscall (disk
  I/O, NFS) — can't be signaled, can't even be kill -9ed
    - Z — zombie: finished, exit code not yet collected by its
  parent
    - T — stopped (suspended)
 
## Commonly used commands

```bash
ps -ef # -e -> every process, all users and -f for full format UID,PID,PPID etc

ps aux 
# a -> all users (this is called as the BSD style with no dash it is equal to -e from above.
# u -> user oriented output, adds USER, %CPU, %MEM, VSZ, RSS, STAT, START, TIME, COMMAND
# x — include processes with no controlling terminal — daemons, cron jobs, kernels' background workers.

# Note that : ps prints RSS and VSZ in kilobytes. (Technically on Linux it's KiB — 1024 bytes — but everyone says KB.)

ps -eo pid,ppid,stat,etime,args
# -e -> same as above
# o -> Output meaning we can choose the custom columns
```

## pid vs pid=

Normally ps -o pid prints a header row with the column name:

```bash
ps -p 1234 -o pid,rss

PID   RSS
1234 12040
```

Add = and the header disappears:

```bash
ps -p 1234 -o pid=,rss=

1234 12040
```
---

## Learning about few fields

### %CPU — average CPU share over the process's entire life

The formula is:

```bash
%CPU = (total CPU time consumed) / (elapsed wall time alive)
```
It's a lifetime average, like a batting average — not a speedometer.

For instantaneous usage, top.

### %MEM — how much of the machine's RAM this one process holds

```
%MEM = RSS / total physical RAM × 100
```

#### What is RSS

RSS — resident set size, "the RAM bill". 

The resident set is the set of process's memory pages physically present in the RAM right now. Everything else it might 'own' is either swapped out, on disk, or never touched.



  Caveat: shared memory (shared libraries) is counted in every
  process's RSS that maps it, so summing %MEM across processes
  can exceed 100%. Don't sum RSS column-wise and panic.
# 1. Signals
  
A signal is a small notification the kernel delivers to a process. Despite the name, the kill command doesn't only "kill" — it sends signals. Different signals mean different things.

```bash
kill -l        # list every signal your system knows
```

The ones you must know cold:

| Signal    | Number | Meaning                                      | Can the process catch/ignore it? |
|-----------|--------|----------------------------------------------|----------------------------------|
| SIGTERM   | 15     | "Please shut down gracefully" (default for `kill`) | Yes — process can clean up and exit on its own terms |
| SIGKILL   | 9      | "Die immediately, no cleanup"                | No — kernel kills it outright; cannot be caught or ignored |
| SIGINT    | 2      | Interrupt (what `Ctrl+C` sends)               | Yes |
| SIGHUP    | 1      | Hangup (terminal closed); often repurposed to "reload config" | Yes |
| SIGSTOP   | 19     | Pause process                                 | No — cannot be caught or ignored |
| SIGCONT   | 18     | Resume a paused process                       | Yes |
| SIGQUIT   | 3      | Quit + dump core                               | Yes |
| SIGCHLD   | 17     | "A child of yours just died" (sent to parent) | Yes |
| SIGUSR1/2 | 10/12  | User-defined, app-specific                    | Yes |
