# Worker 0.1.53+52108a1e

## What changed since worker-v0.1.52-cb612d7d9725

- Worker 0.1.53: every forge the worker starts for a task runs in a jail of its own, and a rewritten server or a retired device key is repaired
- Worker: imd service install --server names a self-hosted plane on every start the service makes
- Worker: the forge jail is run with real forge under bubblewrap in CI, and nothing outside the checkout is writable in it
- Worker: its own forge runs in a jail, and a rewritten server or a retired device key is repaired

Source commit `52108a1ee14e`.
