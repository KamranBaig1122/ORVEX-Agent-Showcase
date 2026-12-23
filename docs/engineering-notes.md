# Engineering notes

Selected problems from building ORVEX-Agent, and how the design handles them.

## A lost response is not a failed request

GitHub may complete a merge even when the network drops the reply. A simple retry could create duplicate work.

The agent records its intent before each remote write. After an unclear result, it looks up the real state on GitHub and continues from there.

## A successful merge can still be the wrong result

The main branch can change while a pull request is being merged. The agent therefore compares the merged file tree and commit ancestry with the version it validated. If they differ, it gives no publication credit and pauses writes to that repository only.

## The model's word is not evidence

An LLM can say that a requirement is met and quote convincing code. Early designs relied too much on those excerpts.

Acceptance now depends on verifiers owned by the agent. They read the exact merged files and record the commit, the file and the outcome.

## A Git lock that blocked its own recovery

A leftover `index.lock` could interrupt a task before its branch was checked out. The recovery check then rejected the repository for being on the wrong branch, so it never reached the lock.

The probe now checks the Git administrative directory first. Work resumes once the lock is gone, and the agent never deletes a lock it does not own.

## Provider outages looked like bad code

The inference provider could return HTTP 400 when its model was degraded. Treating that as a rejected prompt used up task attempts.

The agent now recognizes this response as a shared outage. It refunds the attempt and applies a cooldown across all repositories.

## Commits landed on the wrong date

Git ran in a cleaned environment that did not include the timezone, so commits made just after midnight in Karachi carried the previous UTC date. Passing the validated timezone to Git fixed it.

## Generated code should not run with the agent's access

Lint tools execute code from the repository. The agent runs them on a disposable copy with Landlock and seccomp restrictions. If the required kernel support is missing, lint refuses to run.
