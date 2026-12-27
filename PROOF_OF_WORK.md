# Proof of work: Git practical lab

Execution was performed through a GitHub Actions runner on this repository on 27 December 2026.

- Successful run: https://github.com/Haseeb964/devops-git-challenge/actions/runs/52097916804
- Pull request: https://github.com/Haseeb964/devops-git-challenge/pull/1 (merged)
- Branches: main, development, staging.
- Development commit: 6e0b11830aa3f4c4b1ac8f9c309be1e2cfffe095
- Staging/development conflict-resolution commit: 13df90d654c993a8df3250921cda34e0b9b9b572

## Reflections

1. Stashing temporarily stores uncommitted tracked changes so a developer can switch branches without committing unfinished work. Restoring the stash resumes the draft.
2. A merge conflict happens when branches change the same line differently. Inspect the conflict markers, choose or combine the intended changes, stage the resolved file and commit the merge.
3. A pull request enables review and discussion before merging changes into the main branch.
4. Separate development and staging branches allow isolated implementation and validation before production integration.

The linked workflow and pull request contain the authentic terminal execution and commit history.
