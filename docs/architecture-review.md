# Architecture review questions

Kind: reference

Reference: the review questions of tehas-standard std4, copied from
[repository.md](https://github.com/tehas-app/tehas-standard/blob/2026-12-08/std4/repository.md)
section 5, at the stamp `2026-12-08`. Take them again when a later stamp
changes the section.

Every pull request is reviewed against these questions by whoever reviews
it today. A "no" is fixed or answered in the pull request with a reason; a
reason that holds becomes a departure in `docs/architecture.md`. The test
answers what is mechanical; a review never re-checks it by hand.

| Rule | The question |
| --- | --- |
| R1 | Does a piece of knowledge this change touches now live in more than one module? |
| R2 | Does code outside an adapter now name a supplier's path, field, header or command? |
| R3 | Does a decision now read the clock, the network, a file or the environment? |
| R4 | Does untyped data now cross a seam? |
| R5 | Did a module's public surface grow more than what it hides? Is there a new pass-through? |
| R6 | Does a supplier's failure now reach a caller as a raw status? |
| R7 | Does a new test pin a supplier's call shape outside the adapter's own tests? Does a move come with its tests first? |
| R8 | Does the core now depend on the shell or an adapter? |
| R9 | Does a contract term change or go without its parallel step and the release that allows it? |
| R10 | Does the change keep behaviour where it says it does, and is it small enough to review alone? |
| R11 | Does a page or view now draw without the kit, or load a library that is not verified? |
| R12 | Does new code skip the checker, or add an escape hatch? |
| R13 | Does a model or a plugin's core now read the DOM, clock, network or the host API? Does a new or changed model or pure driver module go without its property test? |
| R14 | Does a plugin now make its own copy of a surface the host offers? |
| R15 | Where the repository keeps the oracle: does the interface change here without the prototype and its scenario changing first, or do the prototype and the build disagree at merge? |
| R16 | Does a page or a view add code the repository or the kit already has, use a script, an older pattern or a library where the browser has a native feature, or change without the Modern Web Guidance 1.x guides for the features it touches being read? |
| §7 proofs | Does the change add or change a decision with weight (a permission, a record's state transition, money-like arithmetic, a limit) in JavaScript or TypeScript, where Rust with proofs, in the serving program or a plugin's WebAssembly module, would hold it? Does it move code into WebAssembly whose boundary costs more than the proof buys? Does Rust that makes such a decision change without its proofs? |
| C1-C9 | Does an external API change without its document, schema, surface line or "Changed in" entry? Does a private one change without its readers' version pins and the manifest's new set? |
| A7 | Does a part other than the industry now serve a new page, or add a feature that only a page reaches? |
| A8 | Does a program now take a command for a second task, copy or vendor another program's code, depend on another repository by path or unpinned reference, or read another program's files? |
| C10 | Does a command now print its help, version, wrong usage, errors, prompts or files other than the common way, or use an exit status outside the table? |
| §2.2, §2.3 | Does a new or changed page under `docs/` lack its `Kind:` line? Does the change rename, move or delete a dated record, or leave a plan's, spec's or decision record's status line saying what is no longer so? |
| C11 | Does a feature now turn on or off other than by its flag in the record, is a flag read outside the shell or tested at more than one place, does a building feature pass its `retire-by` without a reason, or does a retired flag's branch stay in the code? |
