# Context Renormalization: A Bounded-Memory Protocol for Multi-Session LLM Work

**A plain-text ledger, rewritten to a fixed character budget at the end of each LLM session, carries what was learned into the next one.**

A Compression Difficulty Score says when the knowledge has outgrown the ledger and has to move into documents or code. The paper illustrates the protocol with one two-session design exercise and measures nothing beyond it.

Stopped. Superseded by [AIS](https://github.com/Anode1/ais), which keeps the knowledge in an index outside the context and recalls it by reference: *Key Lookup versus File Search for a Coding Agent* in [`ais`](../ais/README.md).
