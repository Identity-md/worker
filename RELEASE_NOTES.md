# Worker 0.1.52+cb612d7d

## What changed since worker-v0.1.51-4da614dd3a22

- Foundry pre-flight: Solidity kept under any name forge takes as a source is read for inline config
- CI: the Linux test holds forge to the programs it was seen to start
- Worker 0.1.52: the Foundry pre-flight reads a tree's links, read paths and .env before forge is run
- CI: foundry-linux tries on Linux what a tree's .env reaches through forge, on a draft too
- Foundry pre-flight: a path a test or the compiler may read is followed on disk, and may not leave the checkout
- Foundry pre-flight: a .env that sets the machine's own names is refused before forge is started
- Foundry pre-flight: a link named .sol is read through to its file, whatever that file is called

Source commit `cb612d7d9725`.
