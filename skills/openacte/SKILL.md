---
name: openacte
description: Catalogue of the OpenActe repositories (actrepo, actos, actinstall, actesskey and the rest) with the role, binary and address of each. Use when a task names an act* tool or repository, asks which OpenActe tool does something, or needs to clone, install or read the docs of an OpenActe repository, from Claude Code, Codex or any agent that reads skills.
---

# OpenActe

GENERATED from `registry/*.toml` by `tools/generate_skill.py`: do not edit by
hand; change the registry and regenerate.

## How to use a repository

1. Pick the repository below by its role.
2. Read its `CONTEXT.md`, then its `AGENTS.md` or `CLAUDE.md`, in the checkout or on GitHub, before changing anything. They hold the current state and the rules of that repository.
3. No checkout: `git clone <repository>`.
4. Binary not installed: `cargo install --locked --git <repository>`; with a checkout, `actinstall update` keeps installed binaries current.
5. Each tool lists its commands with `<binary> --help`: trust that over this page.

## When no repository does the job

- A feature is missing from the repository that owns the responsibility: add it to that repository (ROADMAP and ADR first, then tests, then code). Do not work around it with a script, a copy or a shell function elsewhere.
- No repository owns the responsibility: create a new repository for it, with a `registry/<name>.toml` entry here, then regenerate this page. Do not park the responsibility in the nearest repository.
- Two repositories claim the same role: say so and settle the owner before adding anything.

## Repositories

### actautoma (cli)

Workflows that chain several git and gh verbs, plus the gh adapter: ship (push, pull request, optional gate, merge; never merges acteble_api or melos_apps) rename-repo (uses actpath), and version (moves the version of a pubspec.yaml or Cargo.toml by the Conventional Commits since it was set; first port of the 2026-12-09 rule that Makefile targets become generic Rust). Adaptive resolution of the situation is its stated direction (ROADMAP). Does not hold the single verbs on a repository, commit, push, pull, branches, worktrees, pull requests (actrepo), nor run gates itself (actcdi).

- repository: https://github.com/grosjeanbaptiste/actautoma
- binary: `actautoma`
- usage: `actautoma version [--file MANIFEST] [--dry-run]`
- usage: `actautoma rename-repo OWNER/OLD NEW [--dir OLD_DIR] [--root DIR]... [--children DIR]... [--registry FILE] [--bin-dir DIR] [--into DIR] [--local-only] [--dry-run]`
- directory: `actautoma`

### actcast (cli)

Orchestrator of the media and download stack (arr applications, torrent clients, indexers), outside dotfiles: start, stop and health of the services, reactive triggers on indexer changes, declarative wanted films, series, music and books with Recyclarr quality profiles, offline TSV inventory of the local libraries. Limits not documented in its README.

- repository: no remote registered
- binary: `actcast`
- usage: `actcast status|start|stop [--manifest <file>] [service...]`
- usage: `actcast sync --config <file>`
- usage: `actcast index [--dotfiles <binary>] [--out <directory>]`
- usage: `actcast serve --bind <address> --config <file>`
- directory: `actcast`

### actconf (cli)

Every configuration file of the user's apps and systems (settings, preferences, dotfiles), kept in one state repository and applied to each machine. Extracted from dotfiles slice by slice; today it lists and syncs the Stow packages of a machine. The index of every file and folder and of where it is stored is actparc.

- repository: https://github.com/grosjeanbaptiste/actconf
- binary: `actconf`
- usage: `actconf packages`
- directory: `actconf`

### actempo (cli)

Estimates and plans (ADR-0002, owner 2026-12-10): the duration, size and cost of a task, from the facts actqueue and actusext record, and the plan of what runs when (roadmap items of the week included, moving from actusext plan). Scheduler of acts for agentic sessions: given acts (dependencies, priority, deadline, release time, allowed providers, token cost) and sessions, returns a plan saying which act runs on which session and when, and which acts could not be placed and why. Secondary: a slot-based agenda schedule. Does not execute the acts (actserve, actqueue) nor measure token use or budgets (actusext).

- repository: https://github.com/grosjeanbaptiste/actempo
- binary: `actempo`
- usage: `actempo lock RESOURCE... --owner NAME [--shared] [--locks DIR]`
- usage: `actempo unlock --owner NAME [--locks DIR]`
- usage: `actempo locks [--locks DIR]`
- usage: `actempo run --acts FILE --providers FILE [--tick-ms N] [--locks DIR] [--budget] [--live-sessions] ...`
- directory: `actempo`

### actesskey (cli)

Secrets, keys and passwords of the machine in one place: age-encrypted blobs in a store, the age key in the macOS Keychain; values travel on stdin, never on a command line. Replaces dotfiles secret slice by slice. Does not log in to anything itself (actessh, actparc ask it for a credential when they need one).

- repository: https://github.com/grosjeanbaptiste/actesskey
- binary: `actesskey`
- usage: `actesskey init | remove <name> | verify | recipient add <age1…> [--label L] | recipient list | recipient remove <age1…> | rekey | backup-key <file> | restore-key <file> | github <name> <owner/repo> [--as SECRET] | push [name] | target <name> <path> [--mode M] | apply [name] | add <name> [--replace] | add-pair <name> p12|ssh <file> [--replace] | import <dir> --identity <file> | get <name> | list [--age] [--expiring]`
- directory: `actesskey`

### actinstall (cli)

Keeps the cargo-installed binaries of local repositories at their repository latest version (update, sync, list) and installs or removes packages through pipx, uv and npm, recording them in the manifest of the state repository (taking over dotfiles add, remove, search). Does not decide what must be present (actparc knows that and asks it) nor hold the global machine manifest (dotfiles).

- repository: https://github.com/grosjeanbaptiste/actinstall
- binary: `actinstall`
- usage: `actinstall update`
- usage: `actinstall list`
- directory: `actinstall`

### actit (cli)

Does a tool already exist for this need? Answers from actindexer (the catalogue of packages) and kag (reads their documentation, cites sources), with no other search engine and no LLM. Does not generate code nor implement the tool.

- repository: https://github.com/grosjeanbaptiste/Actit
- binary: `actit`
- usage: `actit --name <repo> [--owner <owner> | --contains]`
- usage: `actit "<need>"`
- directory: `Actit`

### actlimit (cli)

Shows the current usage limits of the coding agents (Claude, Codex, agents with a token budget) as one line each, fast enough for a shell prompt. Does not forecast or plan the week (actusext).

- repository: https://github.com/grosjeanbaptiste/actlimit
- binary: `actlimit`
- usage: `actlimit refresh [agent...]`
- usage: `actlimit show [agent...]`
- usage: `actlimit prompt [agent...]`
- usage: `--live keeps only the agents with a process running now`
- directory: `actlimit`

### actmail (cli)

Read-only search over every mailbox listed in the `dotfiles mail` manifest, over IMAP or from the archived Maildirs. Nothing is marked read, moved or deleted; credentials come from actesskey at run time. Does not send mail.

- repository: https://github.com/grosjeanbaptiste/actmail
- binary: `actmail`
- usage: `actmail --since YYYY-MM-DD [account...] [--subject TEXT [--save DIR] [--export DIR]]`
- directory: `actmail`

### actmorph (cli)

Files of every type: a generic catalog and file operations, archives included, that do not depend on media or extension recognition; format-aware metadata is an optional enrichment. Does not orchestrate workflows nor carry media-specific meaning (actcast), per ecosystem.md.

- repository: https://github.com/grosjeanbaptiste/Actmorph
- binary: `actmorph`
- usage: `actmorph scan <library>`
- usage: `actmorph list <library>`
- usage: `actmorph search <library> <text>`
- usage: `actmorph copy <source> <destination>`
- usage: `actmorph archive create <file-or-directory> <archive.zip|tar|7z> | verify <source> <archive> | extract <archive.zip|tar|7z|rar> <new-directory> | remove-verified-source <file-or-directory> <archive> --yes`
- usage: `actmorph move|rename <source> <destination>`
- directory: `Actmorph`

### actname (cli)

Deterministic, offline semantic naming engine: generates names with strategies and JSON output, no network, no LLM. actrepo uses it to name a repository. Does not check that a name is free (actit does).

- repository: https://github.com/grosjeanbaptiste/Actname
- binary: `actname`
- usage: `actname generate --prefix <p>... [--domain "<words>"] [--readme <file>] [--max-length n] [--limit n] [--strategy hybrid|composed|coined] [--exclude <name>]... [--format text|json]`
- usage: `actname --help`
- directory: `Actname`

### actos (cli)

One app to administer the local machine: hardware components, inputs and outputs (network and physical ports), and bytes (files, archives, duplicates, delegated to actmorph); a desktop dashboard without a command, one report per command; disk reports and clean-up of space (ss). Does not provision packages (dotfiles), administer remote servers (actserve) nor index what each volume holds (actparc, which calls actos scan).

- repository: https://github.com/grosjeanbaptiste/actos
- binary: `actos`
- usage: `actos <command>; commands listed by `actos --help``
- directory: `actos`

### actparc (cli)

The index of every file and folder of the user and of where each one lives: local volumes (by UUID), removable disks, cloud storages and replicated folders (ADR 0002). Keeps the index and answers from it, also while a disk is unplugged; actos reads the disks for it. Does not operate servers (actserve), configure machines (actconf) nor install software (actinstall).

- repository: https://github.com/grosjeanbaptiste/actparc
- binary: `actparc`
- usage: `actparc scan PATH... | --all | --md5`
- usage: `actparc find PATTERN`
- usage: `actparc status`
- usage: `actparc ledger [--budget SECONDS] | history LINE | prune --keep N`
- usage: `actparc volume NAME`
- usage: `actparc where FOLDER`
- usage: `actparc move OLD NEW`
- directory: `actparc`

### actqueue (cli)

Job queues: the heavy queue and its lanes (quick, medium, dotfiles, heavy, heavy2), the slots, who waits behind whom, running a job in its turn and returning its exit code (actqueue run, report, state). Does not decide when a job should run (actempo plans, actqueue executes in turn), run the gates (actcdi) nor supervise long processes (actserve).

- repository: https://github.com/grosjeanbaptiste/actqueue
- binary: `actqueue`
- usage: `actqueue report | state | run [--quick|--medium] [--name <label>] [--wait-max <seconds>] -- <command> [args...]`
- directory: `actqueue`

### actrepo (cli)

Manages git repositories by reusing what exists: scaffolding, checking, renaming, workspaces, install. A wrapper and an API over actautoma: every automated workflow (ship, merge, clean up, conflicts, pins, release chains) lives in actautoma. Does not carry the stack verbs docker, db and redis (actstack).

- repository: https://github.com/grosjeanbaptiste/actrepo
- binary: `actrepo`
- usage: `actrepo <command>; commands listed by `actrepo --help``
- directory: `actrepo`

### actsessions (cli)

Gestion et suivi unifiés des sessions d'agents IA (Claude Code, Codex, Antigravity, Aider, etc.) sur une machine locale. Limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/actsessions
- binary: `actsessions`
- usage: `actsessions list [--json]`
- usage: `actsessions live`
- usage: `actsessions inspect <session-id> [--json]`
- usage: `actsessions orphans`
- usage: `actsessions clean [--kill]`
- usage: `actsessions stop <session-id>`
- directory: `actsessions`

### acttex (cli)

LaTeX engine: finds the main .tex file and runs pdflatex, biber and makeglossaries (initial, compile, rebuild). Does not choose between project kinds (actmake calls it).

- repository: https://github.com/grosjeanbaptiste/acttex
- binary: `acttex`
- usage: `acttex <initial|compile|rebuild> [main.tex]`
- directory: `acttex`

### actusext (cli)

Usage of every coding agent (Claude Code, Codex, Gemini, OpenCode and the others), read from their logs: limits and pace, tokens, cost, who served a request lately, the forecast of the budget left in the week. Replaces the dotfiles usage forecast and usage plan scripts. Does not estimate or plan tasks (actempo, ADR-0002 there; actusext plan moves to it) nor render the shell prompt line (actlimit).

- repository: https://github.com/grosjeanbaptiste/actusext
- binary: `actusext`
- usage: `actusext codex`
- usage: `actusext codex tokens`
- usage: `actusext claude`
- usage: `actusext <agent> profile [--days N]`
- usage: `actusext profile [--days N]`
- usage: `actusext <agent> daily|models|projects|sessions [--days N]`
- usage: `actusext claude guard [--days N] [--threshold TOKENS] [--min-requests N]`
- usage: `actusext line <agent>`
- usage: `actusext recommend <project> [--days N]`
- usage: `actusext active [--json] [--within-minutes N]`
- usage: `actusext forecast [--budget USD] [--history-factor N] [--plan-since D] [--json]`
- usage: `actusext plan [--quiet]`
- usage: `actusext plan --forecast FILE --roadmap FILE --today YYYY-MM-DD`
- directory: `actusext`

### baba (cli)

A shell-like CLI you talk to in (controlled) English, powered by pure symbolic AI, with no LLM in the loop. Delegates multi-step workflows to actautoma and session persistence to actsessions (per ecosystem.md); other limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/baba
- binary: `baba`
- usage: `baba "<request in controlled English>"`
- directory: `baba`

### openacte (cli)

Generate the OpenActe agent skill from registry/*.toml: the catalogue of every repository in this folder. Generates only: the registry is the source of truth, the page is never edited by hand.

- repository: https://github.com/OpenActe/openacte
- binary: `openacte-skill`
- usage: `openacte-skill`
- usage: `openacte-skill --check`
- directory: `openacte`

### actart (service)

Legal reasoning engine, Belgian law first: from a need or a file, find the applicable texts, reason about how they apply, answer with citations. Orchestrates specialised repositories (one per legal domain), consumed by tag or rev. Takes the addresses of legal sources from actindexer and reads and cites them through kag; it does not hold either itself.

- repository: https://github.com/grosjeanbaptiste/actart
- binary: `actart-api`
- directory: `actart`

### actedu (service)

Unified map of higher-education curricula and of the graph of academic knowledge (the actcook and actrack equivalent for education); sources are surveyed through kag and actindexer. Limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/actedu
- directory: `actedu`

### actindexer (service)

Index of external data sources (knowledge bases, event providers, third-party services, datasets) and of chosen books and software packages, in one format, for any project. One TOML file per source, validated by Rust, rendered to JSON and served as a public read API at https://indexer.acteble.workers.dev. Does not read or cite the documentation of a source (kag does).

- repository: https://github.com/grosjeanbaptiste/actindexer
- binary: `actindexer`
- directory: `actindexer`

### actserve (service)

Universal Rust orchestrator for the administration of remote servers: domain names (registrars), DNS zones and records, Let Encrypt TLS certificates, WireGuard tunnels, declarative automation engines (OpenTofu, Ansible, Crossplane) and reuse of existing administration repositories, behind a REST API for actserve-ui. Does not provision the local machine (dotfiles) nor run the media pipeline (actcast).

- repository: https://github.com/grosjeanbaptiste/actserve
- binary: `actserve`
- directory: `actserve`

### actserve-ui (app)

Administration interface of [actserve](../actserve): servers, domains and DNS, WireGuard, orchestrations and workflows, ecosystem presets. A Dioxus app, one crate for web, desktop, tablet and phone. Does not hold backend logic (actserve).

- repository: https://github.com/grosjeanbaptiste/actserve-ui
- binary: `actserve-ui`
- directory: `actserve-ui`

### actcook (library)

Knowledge of food and cooking, the actedu equivalent for ingredients and cuisine. Today an ingredient database stored as XML and validated by an XSD schema; amounts per 100 g of edible part, kept per source so provenance is never lost. Limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/actcook
- directory: `actcook`

### actessh (library)

SSH client. Keys and passwords come from actesskey. Does not store secrets (actesskey). Other limits not documented.

- repository: https://github.com/grosjeanbaptiste/actessh
- directory: `actessh`

### actmake (library)

Turns a project into its artifact with one verb, build; the caller picks the engine: Tex (through acttex), Html, Markdown, Cargo, Dioxus, Flutter. Does not detect the project kind (actrepo does).

- repository: https://github.com/grosjeanbaptiste/actmake
- usage: `actmake::build(&System, dir, Engine, &Options)`
- directory: `actmake`

### actpath (library)

Library, no binary yet: the literal forms a renamed repository is written in (slug, directory, home form, encoded file name) and rewriting text that references it; moves, worktree repair and cargo install records are planned, not built. Does not rename the repository (actautoma rename-repo calls it) nor run any git command.

- repository: https://github.com/grosjeanbaptiste/actpath
- usage: `actpath::realign::{for_repo, replace, replace_words, encoded}`
- directory: `actpath`

### actcdi (scaffold)

Executes CI/CD for every repository: runs the pre-commit and pre-push gates (lint, tests, builds), shards a suite and selects the tests to run from the changes. Does not hold the test index (dotfiles test-index), plan (actempo), queue heavy jobs (actqueue) nor supervise processes (actserve).

- repository: https://github.com/grosjeanbaptiste/actcdi
- directory: `actcdi`

### actstack (scaffold)

Technology stack of a project: databases, containers and the services around them. Meant to take over the docker, db and redis verbs of dotfiles project (intent, nothing built yet). Does not manage repositories (actrepo does).

- repository: https://github.com/grosjeanbaptiste/actstack
- directory: `actstack`

### acteag (workspace)

Deterministic any-to-any transformer (ADR 0005), no LLM and no vector store: answers a question from files, URLs, a crawled docs site or a package's docs, citing its sources; extracts tables from documents (one row per entity, the documents vote), scrapes pages into records, ranks alternatives on several criteria, and benchmarks its own pipelines (lab). The web research of this machine goes through it. Limits: it has no search engine (the URL comes first from actindexer); a page behind a login or built by script is not read; the HTTP API does not read tables.

- repository: https://github.com/grosjeanbaptiste/acteag
- binary: `acteag`
- usage: `acteag "<question>" --from <file|dir|url>... [--format json] [--cite papis|bibtex]`
- usage: `acteag "<question>" --crawl <url> --depth 2`
- usage: `acteag "<question>" --docs <eco>:<name>`
- usage: `acteag extract --spec <file> --from <src>... [--format sql|csv|json|compare] [--out <file> | --pack <dir>] [--min-attested <n>]`
- usage: `acteag scrape --spec <file|name>... [--start <url>]... [--out <file>]`
- usage: `acteag decide --method <label> --data <table.csv> --criteria <file>`
- usage: `acteag pack verify <dir>`
- usage: `acteag lab help`
- directory: `acteag`

### actrack (workspace)

Knowledge of football and the FIFA World Cup 2026 prediction project, the actedu and actcook equivalent for sport. Workspace parent: its sub-projects are separate git repositories.

- repository: https://github.com/grosjeanbaptiste/actrack
- directory: `actrack`

### actcorpus (unverified)

Store of knowledge: courses, worked solutions and converted documents (Polytech first), with the Rust chain that mirrors Moodle documents to Drive and checks them. Its README still describes only the fluid-mechanics worked solution. Limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/actcorpus
- directory: `actcorpus`

### actdevice (unverified)

Runs or installs an app (Flutter, Dioxus, or any project with a scripts/device-install.sh hook) on an iOS simulator, an Android device or the host; library entry point session::execute. Limits not documented in its README.

- repository: https://github.com/grosjeanbaptiste/actdevice
- directory: `actdevice`
