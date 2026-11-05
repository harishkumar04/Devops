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
