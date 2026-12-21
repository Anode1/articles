# The Atree Format

**A compact plain-text notation for ascending genealogies: each ancestor is named by the
path of ancestral sexes from the subject, `M` for father, `F` for mother, so `MF` is the
father's mother.**

That path is exactly the classical Ahnentafel (Sosa-Stradonitz) number written in binary,
reading each 0 as father and each 1 as mother. A decimal Ahnentafel number doubles every
generation and soon grows unwieldy; an atree path has one letter per generation, so its
length is simply how far back one is looking, and each line stands on its own, needing no
surrounding file, so any subset can be shared freely.

The paper gives the grammar, exact and reversible conversions to and from Ahnentafel, tool
support (GEDCOM import, an HIR/centimorgan calculator), and the limits: ascending trees
only, and pedigree collapse turns the tree into a graph when the same ancestor recurs
through cousin marriage.

The application is cross-person lineage matching. Two trees that share an ancestor share the
path steps above him, so the paths align the two records of one family without any shared
identifier, and the fields at those positions decide whether the trees meet: names compared
by sound, Y and mtDNA haplogroups on the two uniparental lines, and autosomal centimorgan
sharing.

The shared path itself carries no evidence. Every pedigree contains every path, so a score
built on path agreement alone matches any two people. The 2011 specification argued the
opposite, that an unrelated pair shares a path of k steps with probability 2^-k; the 2026
paper withdraws that argument and states the weight as zero bits.

[atree.pdf](atree.pdf), [doi:10.5281/zenodo.20587715](https://doi.org/10.5281/zenodo.20587715).
