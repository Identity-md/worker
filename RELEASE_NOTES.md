# Worker 0.1.65+6dc728c5

## What changed since worker-v0.1.64-db542b30e3cd

- Worker 0.1.65: README and release row say that two answers with nothing to use, paid for or not, leave a model out until the next whole check, which machines never move up the line, and where an alternative that names the sandbox loses its turn
- Self-test: tests that an answer that gave nothing to use is kept when it comes from a model ahead at the daily check, and from a start that failed with tokens reported
- Self-test: comments say what ends the wait on a model down the line, and what two answers that gave nothing to use cost
- Worker 0.1.65: README and release row say where a machine stays until its daily check, and what an answer that gave nothing to use costs
- Doctor: the lines beneath the self-test say when a running worker asks again, as the worker now does
- Self-test: the test of the second review's sequence says where a machine stays, and what ends the wait
- Self-test: a limit heard on a run the worker's clock stopped is not taken for one that cost nothing to hear
- Self-test: a model whose answer gave nothing to use is asked once more in its turn, and is out at the second such answer
- Self-test: a machine that offers a model no longer asks for the ones ahead of it between whole checks
- Revert "Self-test: a test that a model passed over at no cost, which then names a fault at its turn, is not asked again ahead of the one offered"
- Self-test: a test that the first model ahead that runs ends the asking of the ones ahead
- Self-test: a test that a model passed over at no cost, which then names a fault at its turn, is not asked again ahead of the one offered
- Self-test: comments say where a paid answer that gave nothing to use is kept, and what a broken sandbox costs a day
- Worker 0.1.65: README and release row say the second review's rules and what each costs
- Doctor: every way a check goes past a model or stops at one is a line, with when a running worker asks again
- Self-test: a machine that offers no premium model asks again for the models refused by name every 6 hours, one a check
- Self-test: a model that answers is no longer taken off the list of those ruled out, a line no sequence reached
- Doctor: one guard, not two, for a config with no inference block, and tests of it
- Self-test: a test of the two-model bound on a machine that kept an alternative
- Self-test: an alternative asked in a check that found the machine itself at fault keeps its turn
- Self-test: an alternative whose answer may have been paid for and gave nothing to use is not asked again before the next whole check
- Self-test: a test of the second review's sequence, a model at capacity for 15 minutes with the next one running
- Self-test: a limit told after the model had replied is not asked about again as one that cost nothing to hear
- Self-test: a test that the first model in line is asked again ahead of the one offered, and takes the machine back
- Worker 0.1.65: the README and the release row say how a machine moves back up the line, and what that costs
- Self-test: a model that failed at no cost ahead of the one offered is asked again alone, and takes over when it runs
- Self-test: the comments name the recorded result behind the unread-error rule, and what leaving the line due does
- Self-test: the test of an error after a reply ending the asking covers Codex too
- Self-test: tests that a signed-out start asks the whole line at the next check, and that leaving the line due costs no state a run
- Worker README: a machine at fault from its start asks the whole line at the first check that hears the premium model
- Self-test: a test that a whole check forgets what the one before it ruled out
- Self-test: the whole line stays due until a check hears the premium model
- Self-test: a test that the daily check is a whole one when its jittered day is shorter than a day
- Worker 0.1.65: the comments, the README and the release row say what the code does after the review's fixes
- Self-test: a test of what a machine does after an hour of errors nothing reads on both Opus
- Doctor: tests for which runtime's premium row is read, and for a refused model anywhere in the line
- Doctor: a premium row on a runtime with no approved model is given nothing to name
- Self-test: an error nothing reads leads to the next model only when nothing was spent on it
- Self-test: a check made again after a fault or a limit asks one alternative, not the whole line
- Self-test: an alternative another model answers for leads to the next, and is not asked again until the next whole check
- Self-test: between whole checks each alternative has its turn, so one that fails every time does not keep the next from being asked
- Doctor: a premium row of the contributor's own that does not qualify is said, with what would
- Premium fallback: the comments and the release row say what was measured, not a Codex cause that was not one
- Worker 0.1.65: an account that refuses the built-in premium model is asked for every other approved one, Opus 5.6 before Opus 5.5
- Premium models: a Claude plan without Fable is asked for Opus 5.6 before Opus 5.5
- Self-test: a refused premium model is followed by every other approved one in turn, not the first alone

Source commit `6dc728c5b6a4`.
