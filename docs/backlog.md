# Backlog of the generic repository · `plan:genericbacklog:orchestration-backlog`

Reading order and parent: (`guide:docnav:documentation`).

This backlog holds the open work that a change to this repository discharges: the specification, the rulebooks, the generic documents, the examples and the kind registry, with the Meson layer and the linter declarations that carry them. It holds open work only, and every item keeps the label it was minted with for life: the kind of the label says what the item is, and the first word of its first paragraph says where the item stands.

## Priorities · `sec:genericbacklog:priorities`

**Register (Priorities)** · `reg:genericbacklog:priorities`

Start with release evidence and recovery because a missed change or an unbootable system can outlast the work that caused it. Clarify worker authority before expanding access. Make the installed documents reachable before relying on them for first use. Review policy, mail conversion, signing and vocabulary follow in order of their dependencies. Pass over held or blocked work when selecting a slice (`def:dispatch:priorities-register`).

For every slice read the relevant item evidence and follow (`sec:contributing:verification`) at each candidate tip. The table adds focused checks and identifies work that spans lanes. Other items fit one lane apiece.

|order|slice|rows|items, in order|depends on, and rows larger than one lane|held|
|-----|-----|----|---------------|-----------------------------------------|----|
|1|Release evidence and safe moves|7|(`prob:docs:release-compares-invariant-text`), (`prob:servers:restart-and-rescue`), (`prob:servers:rehearsal-evidence`), (`prob:servers:seal-and-attendance`), (`prob:docs:the-timing-evidence-rule-takes-the-controlled-clock-reading`), (`prob:build:render-test-checks-survive-optimised-python`), (`prob:docs:a-landing-that-changes-a-rule-of-the-specification-carries-its-changelog-line`)|Read the release algorithm and both node guides. Compare trial claims with surviving evidence before revising rescue advice. The seal follows the rehearsal. Test the render checks under ordinary and optimised Python. The timing rule informs both rehearsal and tests.|none|
|2|Worker authority and recovery|9|(`open:dispatch:host-launch-before-arrival`), (`prob:dispatch:read-back-gate-followups`), (`prob:docs:worker-session-and-arrival-text-followups`), (`prob:docs:the-environment-rulebook-says-who-receives-it`), (`prob:dispatch:lifecycle-monitor-states-match-installed-observations`), (`prob:docs:the-example-door-rubric-asks-only-for-what-the-record-shows-and-states-each-mode`), (`open:dispatch:whether-a-loops-acceptance-of-a-proposal-refuses-an-item-already-held`), (`open:dispatch:slice-size-and-allocation`), (`prob:docs:the-dispatch-rules-definition-of-an-invariant-follows-the-charters`)|Read dispatch, lanes, mail birth and the door example together. Settle the host boundary before rewriting arrival instructions. Compare launch, interruption and recovery under each activation state. Confirm driver behavior before changing termination language. Allocation checks inform slice design.|none|
|3|Find every installed page|4|(`prob:build:installed-label-destinations`), (`prob:build:generic-install-map-carries-the-mail-part`), (`prob:build:generic-documentation-installs-under-the-package-doc-root`), (`prob:build:generic-documents-install-natively`)|Read the map, roadmap and deployment rules. Trace installed citations before choosing an installer. The last two items wait on the instance gate accepting native installation (``prob:gates:generic-gate-accepts-a-native-documentation-install``) and the tools index writer and provenance contract (``prob:build:installer-tree-targets-and-index-writer``). Compare two staged installs and the resulting reader paths. Native migration spans lanes.|(`prob:build:generic-documentation-installs-under-the-package-doc-root`) and (`prob:build:generic-documents-install-natively`) held together. Unheld (`prob:build:installed-label-destinations`) and (`prob:build:generic-install-map-carries-the-mail-part`)|
|4|Shared accounts and first use|7|(`open:docs:shared-sign-in-and-protected-folders`), (`prob:docs:retire-first-loop-credential-rollback-exception`), (`open:servers:compute-account-process-visibility`), (`prob:docs:first-estate-setup-and-shared-account`), (`prob:docs:the-face-rule-places-a-loops-own-scripts-and-states-each-reason-once`), (`open:docs:rulebook-render-headroom-budget-or-raised-bound`), (`prob:docs:rulebook-mail-definition-scoped-to-a-host`)|Read credential custody, server isolation, the setup guide and the rulebook. Wait for client evidence and a private rollback route where applicable. Verify isolation before recommending shared use. First setup and confinement each span lanes. Measure a real overlay before editing the mail definition.|none|
|5|Review decisions|9|(`prob:dispatch:a-bar-on-a-tree-with-held-switches-is-run-again-on-the-landed-tree`), (`prob:dispatch:role-roster-impairment-names-independent-reader`), (`open:dispatch:which-review-guarantees-belong-in-generic-rules`), (`open:dispatch:reviewer-test-before-author-tip-gate`), (`open:dispatch:reviewer-network-and-capture-boundary`), (`prob:dispatch:review-protocol-heading-names-both-forms`), (`open:docs:what-bounds-the-growth-of-evidence-in-the-orchestrators-rules`), (`open:docs:principles-and-existing-statements`), (`open:docs:standing-rules-name-their-purpose`)|Read the role roster, review grants and testing principle. Compare both review forms on a changed tree. Decide independence before widening review access. Coordinate the heading with snapshot refresh.|none|
|6|Mail transitions|5|(`prob:mail:host-mail-build-and-conversion`), (`open:mail:pending-restoration-after-sender-deregistration`), (`open:mail:node-service-private-home-traversal`), (`open:mail:worker-workspace-and-mailbox-concept`), (`open:mail:service-work-follows-change-or-population`)|Read both mail specifications and the worker mailbox proposal. Trace old transactions through conversion and check repeated provisioning. Resolve outstanding restorations before switching. Worker provisioning spans lanes.|none|
|7|Signing and publication|7|(`prob:docs:lane-key-custody-states-arrival-condition`), (`open:docs:signed-letter-activation-questions`), (`prob:docs:the-signing-guide-names-its-letters-and-keeps-a-deep-keyrings-sockets-short`), (`open:docs:public-signing-key-conformance-check`), (`prob:docs:subkey-migration-pipe-and-receiving-home`), (`open:docs:refreshed-public-key-forge-registration-route`), (`open:docs:published-package-signing-and-derivation`)|Read the signing guide, signed-letter proposal and package invariant. Check the two activation orders before changing enrollment. Verify forge behavior before prescribing replacement. Activation and package derivation each span lanes.|none|
|8|Proposal and registry vocabulary|2|(`open:docs:proposal-candidate-labels-after-adoption`), (`open:docs:other-language-words-for-existing-kinds`)|Compare candidate links with adopted sources and the kind registry with an importing corpus. Confirm import behavior before changing shared vocabulary.|none|

## Charter · `sec:genericbacklog:charter`

**Convention (Status grammar)** · `conv:genericbacklog:status-grammar`

Every item opens with one of three statuses in bold, followed by the evidence for it, so a reader can triage by the first word and grep it: **OPEN** for work not started or whose remainder is unscheduled, with whatever part landed stated; **ACTIVE** for work a lane carries now; and **PARKED** for a deliberate deferral carrying its reason and revisit condition. A status changes when its evidence does, and the evidence that changed it is stated in the same paragraph; the earlier status and its text stay beneath without local evidence. These are the open statuses of the estate backlog's grammar, ``conv:backlog:status-grammar``, whose closed statuses, DONE, CLOSED and SUPERSEDED, are the words of private records; this repository does not import the estate's corpus, so the grammar is stated here rather than cited.

**Convention (Item kinds)** · `conv:genericbacklog:item-kinds`

An item's kind says what it is, and its status where it stands. A Problem (`prob`) is work assigned: a defect or a change, with its remedy where one is known; a Claim (`claim`) is a finding stated to be verified before it is relied on; an Open Problem or Open Question (`open`) is a design question whose answer is not yet known; a Question (`q`) asks a plain question of a named party; a Goal (`goal`) is a desideratum or a direction without one bounded piece of work; a Decision (`dec`) is a decided rule or form whose adoption or statement is still open; and a Record (`rec`) keeps a measurement or a piece of evidence until its revisit condition decides it. Existing work items retain their Problem identities permanently. The authored backlog profile (`conv:todos:authored-backlog`) admits new To-do heads on explicitly declared surfaces once the tools linter implements that admission; until then new work uses the supported Problem form. Profile adoption never renames an existing `prob` label.

**Convention (Intake and exit)** · `conv:genericbacklog:intake-and-exit`

New items come from letters to the loop and from review findings, sorted at intake into the backlog of the repository whose change discharges them; an item that a change to the tools repository discharges belongs to its backlog, ``plan:toolsbacklog:superloop-tools-backlog``, and one that an estate's operations discharge to that estate's backlog. An item that is met leaves this backlog: the loop's record of the landing names the commit that met it, and what the item established is folded into this repository's documentation rather than kept here as a closed entry. An item whose evidence names private details of an estate keeps those paragraphs in that estate's backlog and names the record that holds them.

**Convention (Working the backlog)** · `conv:genericbacklog:working-the-backlog`

Every worker of every loop receives clones of the bare repositories it needs in its workspace and makes its own checkouts; the loop pushes into and fetches from those bares, and a superloop keeps its own bares of record with mirror bares on the compute server, so that a hand-over is a repository rather than a prepared checkout and a clone on the node is a delta (`rule:dispatch:workers-clone-from-bare-repositories`).

This backlog is worked in slices (`sec:dispatch:slice-work`): the loop sets the priorities and submits rows to the backlog manager by letter; a slice worker, briefed with the workspace, the repository's contributing guide and a budget, reads the backlog with its priorities register, proposes a slice of twenty to thirty rows, or the whole backlog where it holds fewer, and stops; the loop answers that proposal and steers by letter afterwards, never before it. A slice worker never rebases, squashes, amends or force-pushes what it has pushed (`rule:dispatch:lane-branch-merge-in`): when the base branch moves it merges the base in, and a correction after a review is a fixup commit on top, so that a review in flight keeps its anchors and the worker keeps its own trail. The loop's letter chooses a reading review or grants preparation and correction, wholly or in part (`rule:dispatch:review-preparation-and-correction-are-granted`) and (`proto:dispatch:review-branch-landing`). Without a grant the reviewer reports and changes nothing; the loop stages the branch. With a grant the reviewer prepares on its own branch within the rule's bounds. The loop alone makes the commits of record, remade onto the development branch with its own identity and messages, gates them, and pushes the base back into the workspace bares.

Holdings follow the priorities-register definition (`def:dispatch:priorities-register`); selection among unheld items follows the slice protocol (`proto:dispatch:slice-dispatch`).

**Register (Areas)** · `reg:genericbacklog:areas`

An item's area is the subject of what must change to discharge it, and the sections of the open work follow the areas in this order; an item keeps the area and slug of its label for life, so an area shared with the other backlogs names the same subject there.

|area|subject|
|----|-------|
|`mail`|the mail specification's follow-ups: its constants, refusal codes and the questions its implementation lanes raise|
|`estate`|the division of documents between this repository and the others|
|`build`|this repository's Meson layer|
|`linter`|this repository's linter declarations and the values they name|
|`docs`|the specification, the rulebooks and the generic documents where the fix is prose|
|`dispatch`|the specification's dispatch and lanes parts: how a superloop gives its workers their repositories|
|`servers`|the root-full server guides and the CoreOS worked example: the platform baseline, the account model, the verification checklist and the recovery|

## Open work · `sec:genericbacklog:open-work`

### The mail specification · `sec:genericbacklog:open-mail`

**Open Question (Every separate worker has a workspace and mailbox)** · `open:mail:worker-workspace-and-mailbox-concept`

**OPEN.** The mailbox proposal points to adopted properties. Review the remaining decisions (`sec:workermail:open-decisions`) for missing generic guidance on identity, provisioning and recovery. Separate implementation evidence from activation under (`rule:lanes:worker-arrival-activation`).

Earlier status: OPEN — (2026-11-27, proposal; nothing adopted) The mailbox, workspace and one-key-home proposal has nine candidate statements, each of kind proposal. Its open decisions remain in the proposal, and it changes no adopted statement.

Earlier status: OPEN — (2026-11-27, concept proposal under reading, not adopted) A proposed common worker context gives every separate worker a working space, mailbox and one key home, boxed or not. An in-harness subagent acts within its loop’s identity and is excepted; a separate host-driver worker is included, although the adopted boxed-producing rule presently excludes that launch form. The workspace may be open to other processes of the same identity, a stated limit of the unboxed form. The first brief arrives as a letter; the common worker rules tell the worker once how to read it and watch for later mail. The key home starts with the loop’s public key alone; the worker makes its own key there, and the first brief states that key’s name and email. Verifying a letter is a worker instruction using gpg; a possible helper makes a key to the estate’s policy only from those values. A wrong first key is corrected by letter without the loop making or altering the worker’s key. The content and style of acceptance or correction letters, and how often a loop permits key correction, are each loop’s policy. The concept would require amendments to the boxed-producing rule, mail birth and ownership, the verifier-home, custody and enrollment signing statements, and the host credential rule. No tool or amendment is claimed by this proposal; an advance-birth pool is an option to compare with incremental registration.

(2026-11-27, final readings of the proposal) A host workspace placed at the adopted worker folder might avoid amendments that would otherwise bind another location, but its scan cost is untraced; this is an option, not a location decision. The lane launcher’s home plan writes the commit identity `worker@invalid` (``packages/superloop-lane/src/home.rs:1508`` in the tools repository) in the same reserved domain as the proposed worker-key email; the convention, when chosen, keeps the two distinct, as the recommended form’s domain dedicated to worker-key identifiers already asks. The proposal names how its candidates might be adopted and keeps its open questions on arrival, identity, cost, cleanup and verification. No candidate becomes an invariant, rule or requirement by this landing.

(2026-11-30, host mail contract adopted) Host-mail delivery and evidence now follow the separate conversion boundary (`spec:mail:superloop-mail-system`); journal recovery, capacity pins and general retention are not outstanding mechanisms for the converted form. Workspace, arrival and provisioning engineering still remains.

**Open Question (Node-mail service access through a private account home)** · `open:mail:node-service-private-home-traversal`

**OPEN.** A home at 0700 can block a loop identity from private directories and mail (`inv:nodemail:private-correspondence`). A named search grant can fail ancestor validation on reprovisioning. Search permission for others allows traversal without listing, but known paths still need their own protection. Which grants preserve private delivery through repeated provisioning?

**Open Question (Mail-service work follows change or population)** · `open:mail:service-work-follows-change-or-population`

**OPEN.** (2026-11-27, question after a misattributed note) A statement that a mail service’s work follows change and never population was passed along as if it were a design principle. No labelled principle says that; the words occur as an argument in the mail refusal rule. Whether their reach merits a stated and argued principle, which the worker-context proposal could then cite, is open. The proposal does not adopt it.

**Open Question (A pending restoration ends after its sender is deregistered)** · `open:mail:pending-restoration-after-sender-deregistration`

**OPEN.** (2026-11-30, host mail contract adopted; a pre-conversion question) A pending restoration whose sender endpoint is deregistered still needs an end state, because the v0.5.0 contract retained by (`proto:mail:migration`) governs unresolved old transactions until conversion; this is not a request to restore pins or private recovery in the converted service.

Earlier status: OPEN — (2026-11-28, engineering choice) A pending restoration whose sender endpoint has also been deregistered never ends under the current mail text, retaining payload and capacity. Engineering chooses an end state within the two adopted outcomes; this item adds neither a third outcome nor an automatic deletion.

**Problem (Identify the mail provisions that govern during conversion)** · `prob:mail:host-mail-build-and-conversion`

**OPEN.** The transition in (`spec:mail:superloop-mail-system`) names files containing earlier transport provisions. Identify the applicable statements so that a reader can determine which rules govern before conversion (`proto:mail:migration`). Distinguish the shared sender, host implementation and coordinated operational switch from the documentation change.

### The division of documents · `sec:genericbacklog:open-estate`

### The Meson layer · `sec:genericbacklog:open-build`

**Problem (Follow exported labels to installed pages)** · `prob:build:installed-label-destinations`

**OPEN.** Trace each distinct source in the generated label export to the installed page a reader can reach. Include renamed destinations, assembled copies and both mail parts. Identify which root serves each reader before proposing a coverage check. Compare the export and installed indexes from the same package.

**Problem (The generic repository installs its documents by Meson's native rules and retires its install map)** · `prob:build:generic-documents-install-natively`

**OPEN.** (2026-11-03) This repository's part of the tools' native install, ``prob:build:native-meson-install`` in the tools backlog: bite 5, the generic repository a documents-only install by Meson's own rules, and its half of bite 8, its install map's removal. Measured at development e8b83958: the layer is documents-only, but its install still runs the tools' install primitive over the generic install map as an install script, so the documents install by map rather than by Meson's native rules.

**Problem (The generic repository installs its documentation under the package documentation root)** · `prob:build:generic-documentation-installs-under-the-package-doc-root`

**OPEN.** Install reader documentation under the package documentation root and keep program inputs available at their declared paths. Include the guides, examples, decisions, specification parts, environment shapes and release history. Resolve whether the map or native rules carry the inventory, remove obsolete human-only duplicates and check reader links, index provenance and removal records.

**Problem (The generic install carries the mail part to the host's specification root)** · `prob:build:generic-install-map-carries-the-mail-part`

**OPEN.** The base install map lacks a target for ``docs/spec/mail.md``. Install the mail part where the roadmap points, through the map or its native successor (`preview:orch:which-part-to-read`) (`spec:mail:superloop-mail-system`).

Copying source targets alone can leave a stale generated label export. Check the installed export against its package. A new rule such as (`rule:dispatch:letters-carry-communication`) reaches readers through the label export only after regeneration.

Refresh both roots only at verified releases (`rule:deployment:generic-install-from-verified-tag`).

(2026-11-30, host mail contract published) The host mail contract adopted in v0.6.0 has no file of its own at the specification root the roadmap names, which adds weight to this item.

**Problem (The render test's checks survive optimised Python)** · `prob:build:render-test-checks-survive-optimised-python`

**OPEN.** The render test in ``tests/test_rulebook_render.py`` loses its bare assertions under Python optimisation. Make the checks fail explicitly or use a runner that preserves them. Demonstrate rejection of an oversized render and absence of refused output in both modes.

### Linter declarations · `sec:genericbacklog:open-linter`

### Documents · `sec:genericbacklog:open-docs`

**Open Question (Shared sign-ins and protected folders)** · `open:docs:shared-sign-in-and-protected-folders`

**OPEN.** Which client operations may share a provisioned sign-in, and which folders remain private? Compare released client behavior with (`rule:environment:private-credential-custody`) and (`rule:oper:loop-owner-inputs`). Account for refresh, revocation and concurrent use before recommending a setup.

**Problem (Compare invariant text before release)** · `prob:docs:release-compares-invariant-text`

**OPEN.** Extend the release procedure (`alg:contributing:release`) with an independent comparison of the last tag and candidate. Account for added, changed, removed and repeated statements, including text near fenced examples. Explain how to resolve disagreements and present changes for human approval. A clean label count cannot establish unchanged wording.

**Open Question (Whether the rulebook render keeps a measured headroom budget or the hook's bound rises)** · `open:docs:rulebook-render-headroom-budget-or-raised-bound`

**OPEN.** For example, a 9,465-byte render leaves only 35 bytes under the 9,500-byte hook bound (`rule:hooks:rulebook-size-bound`). Two forms answer it, and the choice is the rulebook's owner's: a measured budget, in which the render test fails below a declared minimum headroom such as 100 bytes while the hook keeps 9,500, so that a change approaching the bound is red before it lands; or a raised hook bound with a measured reason, the render's cost in the session's context against what the added bytes carry.

For comparison, a 9,417-byte render leaves 83 bytes. Measure the final render with its overlays before adding a sentence.

Document the space left for overlays in a fresh installation.

**Problem (The timing evidence rule takes the controlled-clock reading)** · `prob:docs:the-timing-evidence-rule-takes-the-controlled-clock-reading`

**OPEN.** (2026-11-17, from the testing-policy design note, fb019819, its part G3) The timing evidence rule says that a time bound that is part of the contract is scaled by measurements from the gate's node (`rule:conformance:ordering-and-timing-evidence`), which conflicts with the newer server rule that no verdict rests on wall time (`rule:server:verdicts-do-not-rest-on-wall-time`). The note's part G3 replaces only the rule's body: a contract about time is exercised through a controlled clock at the production boundary; measurements on a shared instance are reported with their load and do not become a general gate's wall-time verdict; an untouched source file alone does not prove that a failure is unrelated to a change; and failure disposition follows the product's adopted gate, test repair beyond the accepted change belonging to separately scoped backlog work (`prin:environment:testing-serves-the-product`). It is no reason to abolish deadline contracts: a product that needs real-time acceptance changes the server rule explicitly for its scope and names the measurement's conditions.

**Problem (A landing that changes a rule of the specification carries its changelog line)** · `prob:docs:a-landing-that-changes-a-rule-of-the-specification-carries-its-changelog-line`

**OPEN.** Closing a completed item already calls for an Unreleased entry (`sec:contributing:close-and-report`). Decide how readers learn of other rule changes before a release can omit them. Compare a landing check with a lint finding and say which edits need citations.

**Open Question (What bounds the growth of evidence in the orchestrator's rules)** · `open:docs:what-bounds-the-growth-of-evidence-in-the-orchestrators-rules`

**OPEN.** Evidence can grow on every review even when the product needs no correction. A timing record can exhaust a run’s storage and fixtures can cost more than the observations warrant. Review can add evidence without a stopping rule. The testing principle (`prin:environment:testing-serves-the-product`) (`req:dispatch:design-names-focused-tests`) covers tests. Does it also limit retained logs, receipts, fixtures and review rounds?

Proposals for the owner: state who decides when evidence suffices and with what confidence. Apply the testing principle to retained evidence. Preserve independent review while defining when a correction needs another review and when to retire old obligations.

**Problem (Place a loop's own scripts and explain the face history)** · `prob:docs:the-face-rule-places-a-loops-own-scripts-and-states-each-reason-once`

**OPEN.** The face rule (`rule:oper:face-history`) places descriptions, notes, generated state and product sources. Where should a script written solely for a loop’s own use live? Consolidate repeated explanations while preserving where a reader finds the reason for an instruction change.

**Problem (Retire the first-loop credential rollback exception)** · `prob:docs:retire-first-loop-credential-rollback-exception`

**OPEN.** Retire the transitional rollback sentence in (`rule:environment:private-credential-custody`) once a rollback that keeps Claude sign-ins in the private tier is installed on the host. Cite the credential-custody tool's rollback statement and the tools' Claude cutover procedure for the restored launch route when those statements are exported. Until then the exception remains in the rule, where a reader encountering a sign-in at the host's uid can tell whether it is allowed.

**Open Question (Published package derivations and signing generations are specified)** · `open:docs:published-package-signing-and-derivation`

**OPEN.** The adopted package invariant (`inv:architecture:published-package-content-is-signed`) binds what may be published. The signing specification still needs to say which key generation counts after a loop rotates its signing key. The publication route must ask whether packaging on the trusted host without building is a host build under the topology decision. The invariant does not say that the packaging tool itself is not an input; whether its text should say so is open. A proposal from a publishing loop, not adopted, records each publication with its tag and digest.

Compare packaged files to a signed tag on a trusted host. Whether a manifest matched after parsing, rather than byte for byte, satisfies the invariant’s requirement to derive each derived file from fixed inputs remains open.

**Problem (The signing guide names its letters and keeps a deep keyring's sockets short)** · `prob:docs:the-signing-guide-names-its-letters-and-keeps-a-deep-keyrings-sockets-short`

**OPEN.** The signing guide (`spec:signing:gpg-keys-and-commit-signing`) covers letters as well as commits. Reflect both in its title and explain the verifier home at first use. Check agent socket paths under a deep keyring directory and document a short runtime location for extra and browser sockets where needed.

At the procedure's step on revocation certificates (`alg:signing:establish-a-loop-signing-key`), gpg's menu numbers are not the reason codes written in the packet: the first menu entry is written as code 2 and the second as code 1, so that a check comparing the menu number with the packet's code refuses a correct certificate. The procedure's text gains that caution.

**Problem (The dispatch rule's definition of an invariant follows the charter's)** · `prob:docs:the-dispatch-rules-definition-of-an-invariant-follows-the-charters`

**OPEN.** The brief rule (`rule:dispatch:briefs-cite-the-rules-they-state`) already distinguishes continuing obligations from instructions and quoted proposals. Clarify how to recognize background and what to do when a sentence is doubtful. Explain the difference between work that depends on the disputed property and work that can proceed independently.

**Open Question (Should a session see the purpose of each standing rule?)** · `open:docs:standing-rules-name-their-purpose`

**OPEN.** A proposal, nothing decided: what a session loads at its start is rules, while the purposes those rules serve are pointed to and not loaded; a loop’s own handoff notes carry prohibitions forward without their reasons; and the rendered session rulebook and each loop’s face carry no statement of what the loop’s work is for. Should the face explain the loop’s purpose?

**Problem (Workers can reach the rules that apply to them)** · `prob:docs:the-environment-rulebook-says-who-receives-it`

**OPEN.** The audience is settled (`pref:environment:audience`), (`rule:architecture:audience-separation`). Explain how to demonstrate that a worker can read each applicable environment requirement through the charter or a reachable document in each execution form. Try (`req:environment:wall-time-reported`) without installing the global rulebook in worker homes.

**Problem (Explain the evidence and modes for each door request class)** · `prob:docs:the-example-door-rubric-asks-only-for-what-the-record-shows-and-states-each-mode`

**OPEN.** The rubric in ``docs/examples/permissions/door.md`` gives one mode explanation for Git and workspace commands. Check audit, allow and enforce separately for each class, including the effect of referral. Show what the registered validator example establishes from request evidence and what remains unknown about execution.

**Open Question (The adopted operations principles meet three existing statements)** · `open:docs:principles-and-existing-statements`

**OPEN.** Compare the scope and stated purposes of (`rule:oper:compute-on-the-server`) and (`rule:server:server-first-computation`). Which host activities are affected by the difference in wording? Consider whether the detail required by (`req:environment:wall-time-reported`) and the cost of (`rule:dispatch:explicit-read-back`) match their purposes. The gate already explains the value of checking understanding.

**Problem (Adopted worker-session and arrival text gives its reader the needed links)** · `prob:docs:worker-session-and-arrival-text-followups`

**OPEN.** Connect the harness duty and client tool boundary to the worker-session rule and from there to (`scenario:architecture:instruction-surface-contamination`). Explain the effect on workers that previously used an account extension. Distinguish lane workers from other dispatches in the read-back text and clarify the descriptive use of identity-allocation record.

**Problem (The worker-key custody statement names its arrival condition)** · `prob:docs:lane-key-custody-states-arrival-condition`

**OPEN.** (2026-11-28, before an estate activates signing ahead of worker arrival) The custody invariant’s certificate paragraph and its home table describe the activated one-key home without the worker-arrival condition. Before arrival activation the signing section, the custody invariant’s first paragraph and the verifier invariant keep the public-only verifier, and the enrolment invariant, the launch protocol and the read-back gate make the first and second letters enrolment and signed read-back, with the certificate only under activated arrival; the certificate paragraph and three table rows (key home, generation, certificates and records) say otherwise without a condition and are owed that condition before any estate activates signed letters ahead of worker arrival. The urgency is conditional; no implementation or activation is claimed.

**Open Question (Public key-shape conformance becomes a birth and install check)** · `open:docs:public-signing-key-conformance-check`

**OPEN.** The establishment procedure (`alg:signing:establish-a-loop-signing-key`) already checks both expiries. Should birth and release installation also verify the applicable public key shape automatically? Separate what a public key can show from evidence of private key removal and certificate custody.

**Problem (Subkey migration text names a pipe and a prepared receiving home)** · `prob:docs:subkey-migration-pipe-and-receiving-home`

**OPEN.** The adopted rule keeps separate keyring directories even for loops sharing one identity. A pipe can carry the subkey between bridges if diagnostics go to stderr. The migration guide could state that form and that the receiving keyring directory exists before its bridge is used, because otherwise the entry selects the default home keyring. Who may make such a carry is stated in (`rule:signing:repository-local-configuration`): the owner performs it or explicitly authorizes that carry, and no loop decides on its own to make it; the pipe's form and the prepared receiving home remain open here.

Earlier status: OPEN — Does an authorization cover both ends of a transfer between separate keyrings? Clarify the scope of the owner’s approval for each receiving loop (`rule:signing:repository-local-configuration`).

If the amended paragraph is touched again, plainer forms of "each named carry" and "a word" would be "…or explicitly authorizes that carry by naming it…" and "An authorization of one carry grants no standing permission for another…".

**Open Question (Refreshing a registered public key has a forge route)** · `open:docs:refreshed-public-key-forge-registration-route`

**OPEN.** First distinguish replacement with a new key (`rule:signing:one-year-then-a-new-key`) from refreshing a registered copy. Is the latter supported? Verify the reported rejection and the permissions needed for replacement before advising removal or accepting a stale expiry.

**Problem (The rulebook's mail definition is scoped to a host when a node provides node mail)** · `prob:docs:rulebook-mail-definition-scoped-to-a-host`

**OPEN.** When a node offers mail (`spec:nodemail:node-mail-system`), scope the mail definition (`def:oper:mail`) to one host. Budget for the extra words under (`open:docs:rulebook-render-headroom-budget-or-raised-bound`).

**Open Question (Whether the kind registry carries environment words in other languages)** · `open:docs:other-language-words-for-existing-kinds`

**OPEN.** Does the kind registry carry environment words of other languages as further rows of the same kinds? A local extension makes the import refuse with "imported kind relation differs from this corpus", so that a repository written in another language uses the English words meanwhile. Nothing is decided.

**Problem (The generic documents explain a first estate with several loops)** · `prob:docs:first-estate-setup-and-shared-account`

**OPEN.** The server-facing setup, storage, account, networking and operating guidance is supplied by (`guide:rootserver:root-full-server-setup`). The guide distinguishes supplied documents from implementation work and unperformed acceptance. The broader single-account tools, rulebook, hooks and mail onboarding questions below remain open.

Earlier status: OPEN — The public repositories give no path from nothing to a working estate in one account: tools, rulebook, instance, hooks and mail. This item holds the documents' part, and ``prob:homes:first-estate-tools-setup-route`` in the tools backlog the tools' part, the hooks' among it. Nothing says what one rendered rulebook's name and door name where several loops share an account, or where the rendered environment file goes when the person's global file is another's. That a face must not import the rulebook is said nowhere in so many words; only the audience rules imply it (`rule:architecture:audience-separation`). The mail habit, reading and moving a letter as one act with the inbox watcher, is spread over three documents.

### Dispatch and lanes · `sec:genericbacklog:open-dispatch`

**Open Question (How much work belongs in one slice?)** · `open:dispatch:slice-size-and-allocation`

**OPEN.** Would one independently reviewable outcome serve readers better than a count of items (`proto:dispatch:slice-dispatch`)? Compare selection effort and review cost. Consider whether intake needs a dedicated manager, whether priorities should stay beside the items and how allocation remains visible if the plan moves. Account for simultaneous proposals.

**Open Question (Which launches can precede worker arrival?)** · `open:dispatch:host-launch-before-arrival`

**OPEN.** How should the documents describe a separate worker launched under an existing identity without a mailbox? Compare (`def:lanes:host-worker`), (`rule:dispatch:producing-workers-run-in-boxes`) and (`rule:lanes:worker-arrival-activation`). Explain what a separate identity protects, what a shared one exposes and how to leave an unsupported arrangement. Should there be a transitional form? A prompt and a later reply alone cannot demonstrate registered birth.

**Problem (The read-back rule’s remaining texts follow the mail gate)** · `prob:dispatch:read-back-gate-followups`

**OPEN.** Authorization names the latest read-back (`rule:dispatch:authorization-names-latest-read-back`). Align the first work step, watcher relay and correction timings with work that can begin during launch. Define evidence of worker receipt and distinguish time awaiting a reply. Consider the opener order when signing is inactive. Explain why identifying a reply alone does not cure missing mailbox birth (`rule:lanes:worker-arrival-activation`).

**Problem (Distinguish monitor observations from termination)** · `prob:dispatch:lifecycle-monitor-states-match-installed-observations`

**OPEN.** Compare driver and monitor evidence with the lifecycle rules for silence, stall and runaway termination (`rule:lanes:runaway-termination`). A sidecar observation cannot establish that the producer stopped. Identify which component observes, which may terminate and what proves the outcome during a read-back wait.

**Open Question (Signed-letter activation and its remaining decisions)** · `open:docs:signed-letter-activation-questions`

**OPEN.** Distinguish the two enrollment sequences in the signed-letter proposal and the adopted guide (`inv:signing:lane-key-enrollment`). Resolve remaining questions about replay, lost homes, retained records, failure reports and rotation overlap before describing readiness. Check the treatment of an unavailable key at retirement.

Earlier status: OPEN — (2026-11-27, adopted statements, inactive operation) The signed-letter statements are adopted and bind no estate until it activates signed-letter operation, and no tool exists yet; the internal-worker-identity invariant and the signing-at-import rule beside them stand outside that activation condition. Open decisions in the signed-letter proposal include replay, mistaken addressing, a loop key rotating during a worker’s life, a lost home, the extent of the worker’s record, how long a finished worker’s key remains, and how a worker unable to sign reports. The proposal’s second exchange step still carries wording the adopted statements replace, and the retirement order’s deletion of the lane’s private key meets the lost-home case, which leaves that key unavailable rather than deleted. Whether the operations loop’s reading of another loop’s retained letters counts as export remains before the owner. None of these questions adds an activation rule.

**Open Question (Proposal candidate labels after adoption)** · `open:docs:proposal-candidate-labels-after-adoption`

**OPEN.** (2026-11-27) A concept proposal mints candidate labels so its ratification can name each property. Once a property is adopted under another label, a reader may find both. Whether each proposal candidate gains an “Adopted as” pointer, or the candidates remain unlabelled as in another proposal, is an open convention question; it does not rename an adopted label.

(2026-11-28, adopted properties beside proposal labels) The worker-mailbox proposal now points its candidate labels at adopted statements. Two signing-guide citations still point to its open-decisions section beside adopted text, so the convention question includes when those proposal locators remain useful and when they should point to an adopted statement.

(2026-11-30, node-mail record’s landing) The node-mail proposal still names ``sec:publictools:node-mail-evidence``, a section the tools record removed at c84340d3, so that pointer is stale.

**Problem (When to repeat checks after withholding switches)** · `prob:dispatch:a-bar-on-a-tree-with-held-switches-is-run-again-on-the-landed-tree`

**OPEN.** The reviewed tree already needs a gate (`proto:dispatch:review-branch-landing`). When a worker tested with switches withheld from integration, decide whether to require that gate before another review stacks and which checks need repeating on the integrated tree.

**Open Question (Whether a loop's acceptance of a proposal refuses an item already held)** · `open:dispatch:whether-a-loops-acceptance-of-a-proposal-refuses-an-item-already-held`

**OPEN.** (2026-11-25, from the independent reading of the amended register definition; nothing begun) The priorities register states each holding by its extent and names no holder (`def:dispatch:priorities-register`), and the loop reports a holding by its items when it accepts a worker's proposal. Whether that acceptance refuses a proposal that names an item already held, so that two workers do not race to the same items, is as open as it was before the amendment: the definition says what the column records, not what the acceptance checks.

**Open Question (Which review guarantees belong in the generic rules)** · `open:dispatch:which-review-guarantees-belong-in-generic-rules`

**OPEN.** Should the generic grant require an independent review model, unrestricted review rounds or separate working trees and indexes? The generic review grant does not impose them on every loop. The rationing question bears on (`open:docs:what-bounds-the-growth-of-evidence-in-the-orchestrators-rules`); the role roster's impairment wording is a separate item below.

**Problem (The role roster states what an impairment route costs a reader)** · `prob:dispatch:role-roster-impairment-names-independent-reader`

**OPEN.** The generic role roster's impairment column sends production to another provider without saying what happens to an independent reviewer. An instance whose roster requires model independence may pause at that point. The column names the effect and the instance's choice without silently making a crossed producer and its reviewer the same model; whether independence is a generic requirement remains the separate open question (`open:dispatch:which-review-guarantees-belong-in-generic-rules`).

**Problem (The review protocol heading names both forms)** · `prob:dispatch:review-protocol-heading-names-both-forms`

**OPEN.** The review protocol now describes both a loop-staged reading and a granted preparation, while its heading still names staging alone. Rename the heading when the instance's specification snapshot is refreshed, so its locator does not claim that one form is the protocol's whole subject.

**Open Question (A reviewer's new test may share the first gate)** · `open:dispatch:reviewer-test-before-author-tip-gate`

**OPEN.** (2026-11-26, proposal not adopted) A reading proposed showing a reviewer's new test red on the author's tip before accepting the corrected tree; this wider gate demand was not adopted. A cheaper middle way is recorded, not decided: run only that new test on the author's tip in the same gate round. The proposal remains recorded as a proposal, not a new reviewer power or a rule for every loop.

**Open Question (A reviewer’s sources are captured or reached by network)** · `open:dispatch:reviewer-network-and-capture-boundary`

**OPEN.** (2026-11-27, question) A reviewer without network reads the loop’s capture and cannot send away text from it; network access can expose it to text contributed by anyone to a pull request. Before introducing a forge credential or network route, the concept asks what the reviewer needs that capture lacks and whether a wider capture is the simpler answer. The reader, properties and least mechanism are open; no networked review form is adopted.

### The root-full servers · `sec:genericbacklog:open-servers`

**Problem (Seal the inventory and plan operator attendance)** · `prob:servers:seal-and-attendance`

**OPEN.** Show how to stage a checked revision, vary only the secret in a second staging, compare everything else and reject unfilled fields. Keep modes and digests off the machine, compare them after complete placement, remove temporary staging and retain superseded seals separately. Include account names so that later additions trigger a new inventory or wait for reopening. Derive attendance windows from measured rehearsals and copy volume. Give the person a password-free sheet and show where to stop if nobody can reach the panel.

**Problem (What a rehearsal actually proved)** · `prob:servers:rehearsal-evidence`

**OPEN.** Show one row per command, with the system, date, verdict and evidence directory. Mark untried steps. Distinguish instructions for people from executable rows by form. Include independent review of the trial programs, controls that expose the old defect on identical states and an off-machine copy checked by file digest. Derive claims from the files. After a table change, show why a missing partition can mean unknown. Wait for device processing and compare two readings with the last completed row. Should the on-disk table also be compared with the kernel view?

**Problem (A restart and a rescue route for each stage)** · `prob:servers:restart-and-rescue`

**OPEN.** Extend the move and setup guides with a worked route that leaves a complete system reachable by ordinary restart after each stage. Show the surviving boot path and a separate rescue kit with operator instructions, read-only diagnosis, saved boot ranges and digests held off the machine, plain restoration without array assembly and a return to the survivor. Explain why assembly can write before failing. Examine whether a person could accept untried provider rescue with panel access, standard tools and an explicit list of unproved steps. Reconcile both guides before offering any exception.

**Open Question (Which implementation keeps the process-privacy boundary)** · `open:servers:compute-account-process-visibility`

**OPEN.** The boundary settled by (`inv:server:compute-account-process-privacy`) covers compute accounts as defined by their role and use (`def:server:compute-account`), making the loop-account case of (`inv:server:per-loop-isolation`) explicit and also covering non-loop admitted work. A complete implementation shown to keep it remains open; (`sec:serveraccounts:process-privacy`) and (`sec:rootserver:process-visibility`) describe the conformance checks, trusted platform inspection and observed exposure.

Earlier status: OPEN — The proposed visibility boundary and checks are described in (`sec:serveraccounts:process-privacy`), with observed exposure distinguished from an enforced guarantee in (`sec:rootserver:process-visibility`). Ratification and a complete implementation/rehearsal remain open; the existing invariant is unchanged.

Earlier status: OPEN — Should the process boundary under (`inv:server:per-loop-isolation`) specify which processes another compute account can see? Define the limits of any promise.
