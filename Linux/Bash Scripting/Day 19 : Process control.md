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
A process using 400 MB on a 4 GB box shows 10%.

`The trap:` shared libraries such as libc are loaded into RAM once, but every process that uses them counts those pages in its own RSS.

`Analogy:` one library book on a shelf, with 50 students each saying "this book is in my bag". If you add up everyone's bags, you count one book 50 times.

`Example on a 4 GB machine:` 50 processes each show RSS = 100 MB, of which 60 MB is the shared libc. Summing RSS gives 50 × 100 = 5,000 MB, which is more than the 4,000 MB of RAM. The real total is closer to 50 × 40 MB + 60 MB = 2,060 MB. So summing the %MEM column can go past 100%, and that isn't a bug.

For a fair per-process number, use `PSS (proportional set size)`, which splits each shared page evenly among the processes sharing it:

```bash
grep Pss /proc/1234/smaps_rollup
free -h        # the true machine-wide total
```

```bash
# Sample output

Pss:               41200 kB
Pss_Dirty:         33100 kB
Pss_Anon:          32800 kB
Pss_File:           8300 kB
Pss_Shmem:           100 kB
```

- `Pss` is this process's fair share of RAM: about 41 MB. This is the main line.
- `Pss_Anon`is heap and stack memory, which is private to the process. A leak shows up here.
- `Pss_File` is memory backed by files, such as libraries and the binary itself. Part of it is shared.
- `Pss_Shmem` is explicit shared memory.
- `Pss_Dirty` is the part of the share that has been modified.

#### Worked example

A process has RSS = 100 MB, of which 60 MB is shared libc used by 50 processes and 40 MB is its own private data.

RSS counts all 100 MB.
PSS = 40 + (60 ÷ 50) = 41.2 MB.
Add up 50 such processes: RSS gives 5,000 MB, which is wrong. PSS gives about 2,060 MB, which matches reality.

PSS works like splitting a shared Netflix bill evenly, while RSS makes everyone claim the whole bill.

#### How does a process gets memory

This is concept is the foundation to understand before going to understand what is RSS and VSZ. When we run a program the kernel doesn't just hand it the raw RAM. It gives it a `virtual address space` — a private map of addresses the process can use. Think of it like giving someone a blueprint of a 10-floor building before the building is even constructed. 

#### How it works

- Memory is cut into pages, usually 4 KB each. The kernel maps whole pages, not single bytes.
- Each process has its own page table. It lists "virtual page → physical page" or "not mapped yet."
- A hardware unit in the CPU (the MMU) does the translation on every memory access, so it's fast.
- When a process touches a page that has no physical RAM behind it yet, the CPU raises a page fault. The kernel grabs a free physical page, fills in the page table, and the program carries on without noticing. This is lazy allocation, and it takes only microseconds.

The process thinks it has all that memory. The kernel actually builds the rooms (physical RAM pages) only when the process walks into them for the first time. This is called demand paging.

```
Process's view (virtual):          Kernel's reality (physical RAM):
┌─────────────────────┐            ┌─────────────────────┐
│ 0x0000 - 0xFFFF     │            │ page A  ← mapped    │
│ [text/code]  ✓mapped│──────────► │ page B  ← mapped    │
│ [heap]       ✓mapped│──────────► │ page C  ← mapped    │
│ [reserved]   ✗never │   no RAM   │                     │
│   touched           │   given    │                     │
│ [stack]      ✓mapped│──────────► │ page D  ← mapped    │
└─────────────────────┘            └─────────────────────┘
```

- VSZ is the entire left column: everything reserved or mapped, touched or not.
- RSS is only the right column: pages physically present in RAM right now.

#### What is RSS

RSS — resident set size, "the RAM bill". 

The resident set is the set of process's memory pages physically present in the RAM right now. Everything else it might 'own' is either swapped out, on disk, or never touched.

- It is raised by the First write / read of page
- It is lowered when the kernel evicts to swap under memory pressure.
- It can be used to track everything else other than what VSZ is useful for.

#### What is VSZ

VSZ stands for the `Virtual size`

What goes into it:

```python
  VSZ includes:
  ├── code (the binary itself)
  ├── loaded shared libraries (.so / .dylib)
  ├── heap — including memory malloc'd but never written to
  ├── stack space per thread (Linux reserves 8MB per thread by
  default)
  ├── mmap'd files — even if only 1 byte was read
  └── any reserved-but-untouched regions
```

- Useful only for reservation/thread leaks.
- What lowers it: Almost nothing
- What raises it: malloc(), nmap(), thread spawn

| Moment | What happened | VSZ | RSS |
|---|---|---|---|
| Program starts | Code and libraries mapped | ~10 MB | ~5 MB |
| After asking for 1 GB | Kernel reserves addresses only, no RAM given | ~1,034 MB | ~5 MB |
| After writing 100 MB | 25,600 page faults, 25,600 real pages assigned | ~1,034 MB | ~105 MB |
| Process exits | All pages returned | gone | gone |

VSZ jumped by 1 GB the moment the program asked, but RSS only grew as pages were actually touched. This is why a Java or Node process can show a huge VSZ while using little real memory. VSZ alone tells you very little about memory pressure, so look at RSS.

#### Heap Leak(RSS) and Thread Leak(VSZ)

##### Heap vs Thread

First, lets understand what is Heap and Thread. Like when i started this i had a doubt like a thread is using a memory right which is heap so what is the difference between them. So here it is...

Think of a process's memory as having two main areas. The heap is the big shared storage room. Whenever your program says "I need space for this object or list", it takes a chunk from the heap, and it's supposed to give it back when done. A heap leak means it keeps taking chunks and never returns them, so real memory fills up. That's why RSS climbs.

A thread is a separate worker inside the same process, running code alongside the others. Each worker gets its own small private desk, called a stack, for temporary stuff like local variables. Linux reserves about 8 megabytes of address space for each desk, but a sleeping thread barely puts anything on it. So a thread leak, where threads keep getting created and never end, grows the reservation, which is VSZ, but real RAM, which is RSS, barely moves.

`Example:`

Let's say you are watching a process

```bash
watch -n 10 'ps -p 1234 -o pid=,rss=,vsz='
# Sizes are in KB, so 45200 is about 45 MB
```
##### Heap memory leak: RSS climbs, VSZ stays flat

`Analogy:` a hotel where guests check in and never check out. Every new guest takes a real, occupied room. The building has the same number of rooms on paper (VSZ), but the occupied count (RSS) keeps rising until there is nowhere left.

In code, the program allocates memory (malloc, new, appending to a list) and forgets to free it. Nothing is cleaned up, so the memory is held forever.

```
 1234  45200   312440   ← t=0
 1234  52300   312440   ← t=10s
 1234  61800   312440   ← t=20s
 1234  87900   312440   ← t=40s
```

`How to read it:`

- RSS(2nd column) is rising steadily, so the process keeps touching new pages.
- VSZ is flat, no new address space is being reserved. The process fills a heap it already set aside. This is common with Java, where -Xmx reserves the heap up front.
- Test: restart the process. If RSS drops back to ~45 MB and then climbs again, the problem is inside the process, not the OS.

`Two honest caveats the dummy numbers hide:`

- In many real programs VSZ also creeps up slowly, because the allocator asks the kernel for more address space as the heap grows. "VSZ flat" is the textbook case, not a guarantee.
- RSS rising isn't always a leak. A cache also grows RSS, but it levels off. A leak keeps climbing with no plateau.

##### Thread leak: VSZ climbs, RSS barely moves

`Analogy:` a company that keeps hiring employees and books each one an 8 MB office, but the employees just sit idle. The bookings (VSZ) go up fast, while the number of people actually using space (RSS) stays tiny.

Every new thread gets its own stack, a private scratch area. Linux typically reserves 8 MB of address space for it, but only the pages the thread really uses become RSS. A sleeping thread uses almost none.

```bash
 1234  45200   312440   ← t=0
 1234  47100   394440   ← t=10s   (+82,000 KB ≈ 80 MB)
 1234  48300   476440   ← t=20s
 1234  49100   558440   ← t=30s
```
That is about 10 threads × 8 MB = 80 MB of VSZ per step, while RSS only inches up. Java threads default to roughly 1 MB, so the step size varies by language.

`How to count threads:`

```bash
ps -o nlwp= -p 1234          # nlwp = number of threads
ls /proc/1234/task | wc -l   # same answer
```

**If that count keeps rising, something creates threads and never ends them. The usual fix is a thread pool with a fixed size.**



#### Summary of RSS vs VSZ

##### Hotel analogy
- Virtual memory is the blueprint. The architect hands you a plan of a 1,000-room hotel with room numbers on it. You can see all 1,000 rooms on paper.

- Physical memory is the rooms actually built. Construction only happens when a guest walks up to a door. If you never visit room 742, it never gets built.

- The page table is the front desk. It's a ledger saying "blueprint room 17 is really building room 203."

##### Mapping this to the terms you saw:

- VSZ (virtual size) is the whole blueprint: every address the process has reserved, used or not.

- RSS (resident set size) is the rooms that really got built, meaning the pages currently sitting in physical RAM.


##### VSZ vs RSS

| | VSZ (Virtual Size) | RSS (Resident Set Size) |
|---|---|---|
| What it counts | All virtual addresses the process has reserved or mapped | Only pages currently in physical RAM |
| Includes untouched memory? | Yes | No |
| Includes swapped-out pages? | Yes | No |
| Includes shared libs (e.g. libc)? | Yes | Yes, in full, so summing RSS across processes overcounts |
| Grows when | The process calls `malloc` / `mmap` (reserves space) | The process actually reads or writes pages (page fault) |
| Useful for | Seeing address-space footprint | Seeing real RAM usage; what the OOM killer looks at |
| Check with | `ps -o vsz` (KB) | `ps -o rss` (KB) |

- VSZ is "what the process claimed": a reservation on paper, so it is mostly noise. It matters mainly for spotting reservation or thread leaks.
- RSS is "what it actually uses in RAM right now": this is the number to watch. The OOM killer ranks victims mainly by this kind of real usage, which is why a process with huge VSZ and small RSS is usually safe.

| | Heap leak | Thread leak |
|---|---|---|
| RSS | Climbs steadily | Almost flat |
| VSZ | Flat (or slowly creeping) | Climbs fast in big steps |
| Analogy | Guests never check out | Offices booked, nobody in them |
| What's wrong | Memory allocated, never freed | Threads created, never finished |
| Confirm with | Restart and watch RSS regrow | `ps -o nlwp` thread count rising |
| Danger | OOM killer fires when RAM runs out | Hits thread or address-space limits, "can't create thread" errors |

#### OOM Killer

When RAM and swap run out, the kernel has to free something or the whole machine freezes, so it picks a process and kills it. Think of a lifeboat that's overloaded: someone has to get off, and the kernel chooses the passenger taking up the most room. It gives every process a score called `oom_score`, based mainly on how much real memory it uses, which is roughly its `RSS`. The `biggest score loses`. That's why VSZ doesn't matter here: a process with huge reserved space but small RSS is safe, while one with big RSS is the target. You can see the `score in /proc`, in a file called `oom_score`, under the `process ID`.

##### What is Swap?

Swap is a chunk of disk the kernel treats as emergency overflow RAM. When memory gets tight, it moves pages nobody has touched lately out to disk, which frees real RAM for active work. Think of a desk that's full: swap is a filing cabinet next to it, where you stash papers you aren't using right now. It doesn't fix a leak, because the leaking process keeps growing. What it does is buy time: the machine slows down instead of killing something instantly, so your monitoring can alert you before anything dies. The catch is that disk is far slower than RAM, so a heavily swapping server crawls.

```bash
free -h            # shows RAM and Swap totals
swapon --show      # lists swap devices/files
```

##### How to check the OOM score?

For a process ID, say 1234, run cat /proc/1234/oom_score to see its score. A higher number means it's more likely to be killed. You can also run `cat /proc/1234/oom_score_adj`, which is a `manual nudge from minus 1000 to plus 1000`. `Minus 1000 makes a process effectively unkillable, and positive values make it a more likely victim`. 

```
oom_score = (RSS + swap used + page tables) / (total RAM + total swap) * 1000
            + oom_score_adj          (then clamped to 0..1000)
```

- The scale is 0 to 1000. A process holding about half the machine's memory scores about 500.
- The number means nothing alone. It is only a **ranking**: the highest score is killed first.
- It is driven by **RSS**, not VSZ. A huge reservation with small RSS is safe.

##### What is the OOM score adj?

It's a dial you set yourself, from minus 1000 to plus 1000, and it gets added to the score. Set it to minus 1000 and the process is never killed, whichis useful for something critical like your database or the SSH daemon. Set it to a positive number, like 500, and you're volunteering that process as a sacrifice, say for a disposable batch job. Kubernetes uses exactly this: it sets different adjustments for guaranteed, burstable and best-effort pods, which is why best-effort pods die first on a memory-starved node.

To see which process is the biggest candidate right now, you can sort by RSS with ps aux, sorted by memory.

```bash
ps -eo pid,rss,comm --sort=-rss | head
ps aux --sort=-rss | head -n 6

# the score (higher = killed first)
cat /proc/1234/oom_score

# the manual adjustment (-1000 to +1000)
cat /proc/1234/oom_score_adj
echo -500 | sudo tee /proc/1234/oom_score_adj # temporary lost on restart

docker run --oom-score-adj=-500 myimage
```

###### How this is useful in Kubernetes

You can't set it directly. The kubelet derives it from the pod's QoS class:

| QoS class | oom_score_adj | Fate |
|---|---|---|
| Guaranteed (requests = limits) | -997 | killed last |
| Burstable | between 2 and 999 (bigger request = lower value) | middle |
| BestEffort (no requests/limits) | 1000 | killed first |

A container that exceeds its own memory limit is killed by its cgroup, not by the node-wide OOM killer. It shows as `OOMKilled` with exit code 137 (128 + signal 9).

###### Permanent: systemd service

Edit the unit file (or `sudo systemctl edit myapp`):

```ini
[Service]
OOMScoreAdjust=-900
```

##### How and when Linux checks it

- There is no polling daemon. The check is event-driven.
- When the kernel can't find a free page, it first drops page cache and uses swap. If that still isn't enough, it calls the OOM killer (`out_of_memory()` in the kernel source).
- It scores every eligible process, picks the highest, kills it, and logs the kill to the kernel log.


# Signals
  
A signal is a small notification the kernel delivers to a process. Despite the name, the kill command doesn't only "kill" — it sends signals. Different signals mean different things.

```bash
kill -l        # list every signal your system knows
kill 1234          # send SIGTERM to PID 1234 (needs a numeric PID)
kill -9 1234       # send SIGKILL — last resort
pkill -f myscript  # find processes by name/pattern and signal them, no PID needed
pgrep -f myscript  # same matching, but just prints PIDs (no signal)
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


## The production rule: TERM, wait, then KILL.

```bash
kill 1234                     # polite request
sleep 5
if kill -0 1234 2>/dev/null; then
   echo "still alive, escalating" >&2
   kill -9 1234
fi
```

## The pre-flight check: kill -0

kill -0 <pid> sends no signal at all — it only checks "does this process exist, and can I signal it?" and reports via exit code. This is the standard way to check aliveness:

- Exit 0 → process exists and is yours to signal
- Exit non-zero → it's gone (or not yours)

## pgrep vs pkill

pgrep finds PIDs by pattern and prints them. pkill finds the same PIDs and sends them a signal (SIGTERM by default). They share the same matching flags.

```bash
pgrep nginx          # prints: 812 813 814
pkill nginx          # same as: kill $(pgrep nginx)
```

pkill is safer than kill $(pgrep nginx)

| Code | Meaning                       |
|------|-------------------------------|
| 0    | At least one process matched  |
| 1    | No match                      |
| 2    | Bad syntax                    |

## Different flags

### -f: match the full command line

By default, matching is against the process name only.

```bash
# Two processes running:
#   python3 backup.sh --verbose
#   python3 cleanup.py

pgrep python3                     # both (name is "python3")
pgrep backup                      # nothing: "backup" isn't the process name
pgrep -f backup                   # finds it: matches the full cmdline
pgrep -f "backup.sh --verbose"    # even more specific
```

`Trap:` pkill -f matches `any process whose command line contains the pattern`. That includes the shell running your own command. pkill -f "backup.sh" inside ssh host 'pkill -f backup.sh' can kill the ssh session's own shell, because backup.sh appears in its command line. A common workaround is the bracket trick: pkill -f "[b]ackup.sh". The regex matches the target but not its own text.

##### The `pkill -f` Bracket Trick

**Problem:** `pkill -f` matches the full command line, including the shell that launched it.

Example:
```bash
ssh host 'pkill -f backup.sh; echo done'
````

On host, sshd starts a shell to run your string:

```bash
PID 900   bash -c pkill -f backup.sh; echo done     ← the wrapper shell
PID 901   pkill -f backup.sh                         ← pkill itself
PID 450   python3 backup.sh                          ← the real target
```

The shell command also contains `backup.sh`, so `pkill` may kill its own wrapper shell, causing SSH to disconnect before `echo done` executes.

###### **Solution: Use the Bracket Trick**

```
pkill -f '[b]ackup.sh'
```

- `[b]` is a regex character class that matches `b`.
- The actual script `python3 backup.sh` matches.
- The wrapper shell contains the literal `[b]`, so it does not match.

### **Remote execution**

```
ssh host 'pkill -f "[b]ackup.sh"; echo done'
```

**Key takeaway:** The bracket trick prevents `pkill -f` from matching its own command's wrapper shell.

| Process       | Command line text             | Contains `backup.sh`? | Matches `[b]ackup.sh`? |
|---------------|-------------------------------|-----------------------|------------------------|
| Real script   | `python3 backup.sh`           | Yes                   | Yes                    |
| Wrapper shell | `bash -c pkill -f [b]ackup.sh` | No (contains `[b]`)   | No                    |

### -a flag

Use pgrep -a to see what you're matching. It prints the PID plus the full command line:

```bash
pgrep -af backup
# 4521 python3 /home/harish/backup.sh --verbose
```

### -x: exact name match

Without -x, the pattern is a regex substring match.

```bash
# Running: nginx, nginx_exporter, nginx-prometheus
pkill nginx      # kills ALL THREE (monitoring dies with the web server)
pkill -x nginx   # kills only the process named exactly "nginx"
```

### -u user: restrict by owner

```bash
pkill -u harish node        # only harish's node processes
pgrep -u harish -a python3  # list only harish's pythons
```

## Various state of process and signal handling them

| STAT | Meaning              | Can any signal kill it? | Fix                       |
|------|----------------------|-------------------------|---------------------------|
| R/S  | Running/sleeping     | Yes                     | kill, then kill -9        |
| Z    | Zombie               | No (already dead)       | Fix or kill the parent    |
| D    | Uninterruptible I/O  | No (until I/O returns)  | Fix storage or network    |

### Uninterruptible sleep (state D)

The process is blocked in a kernel I/O call (a dead NFS mount, a hung disk, a failing SAN). The kernel only delivers signals when the process returns from that call, and it's stuck inside it.

```bash
PID   STAT  WCHAN
7788  D     nfs_wait_bit_killable
```

- Signals queue up but aren't delivered until the I/O returns.
- Fix the I/O path, not the process. Restore the NFS server or network, unmount (umount -f or umount -l), or fix the disk.
- Many D-state processes with a rising load average and low CPU usage is the classic sign of storage trouble.


## What `kill -0` Does

`kill -0` sends **no signal**. It only checks whether a process exists and whether you have permission to signal it.

The kernel performs two checks:

1. Does the PID exist? If not, returns `ESRCH` (No such process).
2. Do you have permission to signal it? If not, returns `EPERM` (Operation not permitted).
3. If both checks pass, returns exit code `0`.

The shell converts both failures into exit code `1`.

### The Two Failures Look the Same

```bash
kill -0 999999
# No such process → exit 1 (process is dead)

kill -0 1
# Operation not permitted → exit 1 (process exists, but you lack permission)
```

Only the error message differs. Therefore, `if kill -0 "$pid"` treats both cases as failure.

### When This Becomes a Problem

Suppose a root-owned daemon is running, but your script runs as a normal user:

```bash
pid=$(pgrep -x sshd | head -1)

if kill -0 "$pid" 2>/dev/null; then
    echo "alive"
else
    echo "dead"   # WRONG: process may be alive but permission is denied
fi
```

This can happen when:
- Nagios checks a root-owned PostgreSQL service.
- A CI user checks a process started using `sudo`.
- A normal user monitors another user's process.

For your own processes (especially PIDs obtained using `$!`), `kill -0` is generally reliable because permission issues are unlikely.

### Fixes When Process Ownership Might Differ

**1. Use `ps -p`**

```bash
if ps -p "$pid" >/dev/null 2>&1; then
    echo "alive"
fi
```

**2. Check `/proc` (Linux only)**

```bash
[ -d "/proc/$pid" ] && echo "alive"
```

**3. Use `pgrep` for name-based checks**

```bash
pgrep -x sshd >/dev/null && echo "sshd running"
```

**4. Run as root (when appropriate)**

Root can signal processes owned by other users, avoiding most `EPERM` issues.

### Which Method Should You Use?

| Situation | Use |
|---|---|
| Your own child process or `$!` | `kill -0 "$pid"` |
| Another user's process | `ps -p "$pid"` or `pgrep` |
| Linux-only script | `[ -d "/proc/$pid" ]` |

## Zombies Pass `kill -0`

A zombie is a process that has already exited, but its parent hasn't collected its exit status using `wait()`.

Its PID entry still exists in the process table, so `kill -0` succeeds.

Example:

```bash
# Create a zombie process
python3 -c 'import os,time; pid=os.fork(); os._exit(0) if pid == 0 else time.sleep(60)' &
```

Check the process:

```bash
kill -0 "$!" && echo "kill -0 says alive"

ps -o pid,stat,cmd -p "$!"
```

Example output:

```text
PID   STAT  CMD
4521  Z     [python3] <defunct>
```

`Z` means zombie.

### Check Whether a Process Is Actually Running

```bash
state=$(ps -o stat= -p "$pid")

if [[ -n "$state" && "$state" != Z* ]]; then
    echo "running"
else
    echo "dead or zombie"
fi
```

**Key Takeaways**

- `kill -0` sends no signal; it checks process existence and signal permissions.
- Exit code `1` can mean either the process is dead or permission is denied.
- `ps -p` and `/proc` can help check process existence without signal permission.
- Zombies can pass `kill -0` because their PID entry still exists.
- To fix a zombie, fix the parent process so it collects the child's exit status using `wait()`.

**Remember:** `kill -0` answers "Does this PID entry exist and can I signal it?" It does not guarantee that the process is actually running.

#  What "hung" actually means

A process that has run for a long time isn't necessarily hung. Your database has been up for 200 days and is healthy. So before your killer script touches anything, you need a definition of hung that doesn't murder legitimate long-running services.

The practical production definition is a combination:

1. Runtime exceeds a threshold (e.g. more than 30 minutes), AND
2. It's the kind of process that shouldn't run that long — backups, one-off jobs, cron-launched scripts, migrations
