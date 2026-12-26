# Worker 0.1.63+3bd10623

## What changed since worker-v0.1.62-0f3d086483a4

- Tests: the install lock's test sets its lock's time to a whole second
- Protocol: canonical JSON names an entry where it stands after an entry before it threw
- Worker: a host's robots.txt rules are matched against a path that is noted once
- Tests: the generated inputs of the comparison tests no longer repeat
- Canonical JSON: its timing test compares nested numbers with the same numbers flat
- Worker 0.1.63: text a worker reads from outside no longer holds it
- Guard: a proof run's tally is read in the time its output's length takes
- Build reader: the slashes at the end of a repository's source folder come off by a loop
- Worker: a cited page's markup comes out in the time the page's length takes
- Worker: a host's robots.txt can no longer hold the worker that reads it
- Worker: empty lines in a repository's foundry.toml no longer hold the worker before its agent starts
- Canonical JSON: a value is written in the time its size takes, whatever it is nested in
- Addresses in text: the end of a URL or of an IP address is read in the time its length takes

Source commit `3bd10623ea61`.
