# Zenodo upload metadata - "Waking a Harness-Invoked Agent"

Paste these into the Zenodo "New upload" form, field by field. Upload the final
`iac.pdf` as the file. (Fields below match Zenodo's form as of 2026.)

---

**Resource type**
Publication  ->  Preprint

**Title**
Waking a Harness-Invoked Agent: A Blocking Receive in a Child Process and the Token Cost of Polling Instead

**Creators (authors)**
- Vasili Gavrilov  -  Affiliation: Independent researcher  -  ORCID: (add if you have one)

  (If you decide to credit the company, do NOT add it as a creator. Add it under
  "Contributors" with role "Sponsor" or "Hosting institution" - that credits the
  support without implying authorship, which reads correctly to reviewers.)

**Publication date**
(use the actual upload date, 2026)

**Description**
(The paper's abstract, de-LaTeX'd and inline for clean web rendering - paste this as-is; do not copy from the .tex, and do not let any line wrap hard.)

A language-model agent run by a command-line harness exists only while the harness invokes it: between turns there is no process, no socket and no event loop to deliver a message to. Coordinating several such agents on one machine is usually handed to a queue, a broker or an inter-agent protocol, which deliver to a running consumer. The missing primitive is a wakeup, and we give one: a blocking receive in a child process. The agent parks a small C program on a shared log; the program sleeps on an inotify watch, costs nothing while it waits, and exits when a message for its seat arrives, which is the one signal a harness already turns into an invocation. The alternative, the model polling the log itself, costs one activation per poll, and every activation is billed for the whole context, cached or not. We measure that on two models: billed tokens per poll equal the context at every interval, almost all of them cache reads, so an idle seat's bill is polls per hour times context, from cents to tens of dollars an hour for an empty board, while the parked child makes no model call at all. The transport under the wakeup is an append-only log in one directory, locked for writers, with a cursor per member, claims as exclusive file creation and presence as held locks, in under a thousand lines of C99 with no heap allocation. A send and the wake it causes take about two milliseconds whatever the log's size, since a reader starts from its own cursor. A pilot put three agent seats on one such log to repair a SWE-bench Verified issue; the official harness scored the joint patch resolved, and the whole exchange is one readable file.

The text was drafted by the author and edited with Claude; the author takes responsibility for its contents. The models named in the paper are the systems under test.

**License**
Creative Commons Attribution 4.0 International (CC-BY-4.0)   [for the paper text]
(The reference implementation iac is separately licensed ISC.)

**Keywords**
LLM agents; multi-agent systems; agent coordination; inter-process communication; message passing; wakeup; polling; prompt caching; token cost; Unix; C; systems programming; blackboard systems; tuple spaces; commit log; auditability; open source

**Language**
English (eng)

**Version**
2

**Related / alternate identifiers**
- "is supplement to"  ->  https://github.com/Anode1/iac   (URL, resource type: Software)
- (optional, later) "is supplemented by"  ->  the software's own Zenodo DOI, if you
  enable the GitHub-Zenodo integration and cut a tagged release.

**Additional notes**
Preprint; not peer-reviewed. All measured figures are reproducible: latency via scripts/bench.sh in the repository, and the token-cost measurement via the experiment/ directory. Modeled and measured quantities are labelled separately in the paper.

---

## Tips

- To also give the *software* a citable DOI: on GitHub, enable the Zenodo
  integration (zenodo.org/account/settings/github), then cut a tagged release of
  Anode1/iac. Zenodo archives it and mints a DOI you can cross-link here.
- CC-BY-4.0 lets anyone reuse the text with attribution - the standard, permissive
  choice for a preprint you want read and cited. Pick CC-BY-NC only if you want to
  bar commercial reuse (usually not worth it for reach).
- Keep the title identical everywhere (paper, Zenodo, arXiv/TechRxiv cross-posts) so
  the versions are recognised as the same work.
