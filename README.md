# Nullary `()`

> Zero arguments. Questionable return values.

I work on small, practical developer tools for the things that tend to get noticed only when they break: release versions, CI runs, Git handoffs, test reports, and account renames.

```text
$ whoami
Nullary0
$ uptime
Works on my machine. Sometimes.
```

**[Explore the portfolio](https://nullary0.github.io/)**

## // Projects

**[RenameRadar](https://github.com/Nullary0/RenameRadar)** · [v1.2.1](https://github.com/Nullary0/RenameRadar/releases/tag/v1.2.1)  
Find stale GitHub usernames in local links, Actions references, CODEOWNERS and remotes. [Try the browser scanner](https://nullary0.github.io/RenameRadar/).

**[MatrixProof](https://github.com/Nullary0/MatrixProof)** · [v0.6.0](https://github.com/Nullary0/MatrixProof/releases/tag/v0.6.0)  
Audit recorded GitHub Actions job and step outcomes on a specific run attempt and commit.

**[ReleaseGuard](https://github.com/Nullary0/ReleaseGuard)** · [v0.6.0](https://github.com/Nullary0/ReleaseGuard/releases/tag/v0.6.0)  
Catch release drift across project manifests, changelogs, README references, tags and Python wheels.

**[ContextCheckpoint](https://github.com/Nullary0/ContextCheckpoint)** · [v0.7.0](https://github.com/Nullary0/ContextCheckpoint/releases/tag/v0.7.0)  
Save a local Git handoff, then check whether the selected files, branch and commit still match when you come back.

**[ReportCapsule](https://github.com/Nullary0/ReportCapsule)** · [v0.4.0](https://github.com/Nullary0/ReportCapsule/releases/tag/v0.4.0)  
Check that an exported Playwright HTML report still has its referenced attachments before you share it.

## // A green check isn't the whole story

For a real [ContextCheckpoint release run](https://github.com/Nullary0/ContextCheckpoint/actions/runs/52113329849), the two MatrixProof audits gave:

```text
PASS  2/2 required jobs   (Linux + Windows)
FAIL  2/3 required jobs   (macOS was cancelled)
```

The same run, a different required-job policy. Linux and Windows passed; macOS remains unverified. MatrixProof checks recorded evidence, not whether individual tests ran.

## // How I like to build

- Local-first tools and readable source.
- Small, reproducible examples with explicit limitations.
- Tests that catch the boring failures before they become exciting ones.

All five projects are MIT-licensed. Found something broken? Open an issue in the relevant repository with a small reproducible example.


`return caffeine - bugs;`
