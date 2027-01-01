# Dreamshift: areas for improvement

1 January 2027 · Tejashr77 · [Word version](Dreamshift-Areas-for-Improvement.docx)

An independent review of [Dreamshift](https://github.com/dreamshiftdev/dreamshift). It is not an official project document.

## Summary

Dreamshift can improve most in three areas: keeping people's work safe when something fails, staying fast during long use, and working for more people (Windows and non-English users). Security on shared servers and very large source files also need attention.

The project starts from a strong base. It has more than 1,000 test files, its type check passes, and its web and phone apps are checked against each other for missing features. On 1 January 2027 it had 317 open issues, 145 of them labelled as bugs.

## Improvement areas

### 1. Protect people's work

Some work can be lost when the connection or the server stops at the wrong moment.

- **Evidence:** open reports describe a new chat lost when the server is killed within a second ([#8627](https://github.com/dreamshiftdev/dreamshift/issues/8627)), attachments lost when leaving a chat during upload ([#8797](https://github.com/dreamshiftdev/dreamshift/issues/8797)), and to-do notes lost while the service is down ([#8926](https://github.com/dreamshiftdev/dreamshift/issues/8926)).
- **Improvement:** save new chats to disk before confirming them, keep drafts and uploads until the server accepts them, and test by stopping the server mid-action.

### 2. Reduce data use and slowdowns

Long use costs more data and time than it should.

- **Evidence:** an open chat on a phone is reported to download 55 to 240 MB an hour ([#8018](https://github.com/dreamshiftdev/dreamshift/issues/8018)). The nightly job is reported to pause the service for seconds while it reads every chat ([#8017](https://github.com/dreamshiftdev/dreamshift/issues/8017)).
- **Measured here:** the web app downloads about 1.3 MB compressed when it first opens, and two files make up 87% of it. Later visits use the browser's cache.
- **Improvement:** send phones only what changed, skip chats with no new activity, and load rarely used pages only when opened.

### 3. Support Windows properly

The server opens on Windows, but features that need a Unix shell fail. Dreamshift documents the server as macOS and Linux only, so this would be a new capability.

- **Measured here:** a scheduled-job check that only runs `echo ok` failed in 3 of 3 attempts with `spawn /bin/bash ENOENT`.
- **Improvement:** find the shell in one shared place, and tell people what to install when it is missing.

### 4. Work well in every language

People who write in other scripts get a weaker product.

- **Evidence:** Arabic, Hebrew and Persian text is shown left to right ([#6349](https://github.com/dreamshiftdev/dreamshift/issues/6349)). Memory search misses most notes in Japanese, Chinese and Thai ([#8763](https://github.com/dreamshiftdev/dreamshift/issues/8763)). Search does not find accented words typed without accents ([#2534](https://github.com/dreamshiftdev/dreamshift/issues/2534)).
- **Improvement:** set text direction automatically, use one language-aware search everywhere, and add these languages to the shared test cases.

### 5. Tighten security on shared servers

Agents and former team members can keep more access than people expect.

- **Evidence:** a browser agent can read or clear every site's cookies ([#6779](https://github.com/dreamshiftdev/dreamshift/issues/6779)). A removed person's server browser stays signed in ([#8990](https://github.com/dreamshiftdev/dreamshift/issues/8990)).
- **Improvement:** allow agents only the browser actions they need, and end every session when a person is removed.

### 6. Split very large source files

A few files hold so much code that changes are harder to review and more likely to clash.

- **Measured here:** `web/App.tsx` has 10,403 lines and `server/runner.ts` has 9,955. Twenty source files have more than 2,000 lines.
- **Improvement:** move one feature at a time into its own file, with no change in behavior, and set a size limit for new files.

## Recommended order

Lost work and security come first because they damage trust. Impact and effort are estimates from this review, not the project's own ratings.

| Order | Area | Impact | Effort | First step |
| --- | --- | --- | --- | --- |
| 1 | Protect people's work | High | Medium | Save a new chat before confirming it |
| 2 | Shared-server security | High | Medium | End a removed person's browser session |
| 3 | Data use and slowdowns | High | Large | Send phones only what changed |
| 4 | Languages | Medium | Medium | Set text direction automatically |
| 5 | Windows server | Medium | Large | Find the shell in one shared place |
| 6 | Large source files | Medium | Large | Move one feature out of `web/App.tsx` |

Work has already begun on several of these. Before starting one, check its issue for a claim, an open pull request or a pending maintainer decision.

## Evidence and limits

Items marked "Measured here" were tested on one Windows 11 PC with a downloaded copy of version 0.6.5, which may be behind the newest code. Items marked "Evidence" come from the project's [public issues](https://github.com/dreamshiftdev/dreamshift/issues) and were not reproduced for this report.

Real agent chats, the phone apps and the full test suite were not run. Testing and drafting were done with the help of Claude Code, an AI coding tool.
