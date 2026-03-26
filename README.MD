# Haomo Manifesto

> *"A tree that fills the arms was once a seed at its birth; a terrace nine stories high was raised from mounds of earth; a journey of a thousand miles begins with a single step."*
> — Laozi, Tao Te Ching, Chapter 64

---

## What We Believe

**Modularization is not the destination of architecture, but the starting point of thought.**

Code becomes obsolete. Languages evolve. But the wisdom of *divide and conquer* endures forever.

---

## What Is Haomo

**Haomo** (毫末, *hàomò*) is a lightweight modular development philosophy, derived from the phrase "great trees grow from tiny seeds" — massive systems begin with small, independent modules.

Its name also pays homage to the **Mo** in **Mo**norepo:

> **Ha**w **Mo**dules · Beginning with tiny seeds, achieving through modules

---

## The Trinity

### CFM/P — Layered Module Semantics

| Layer | Meaning | Description |
|-------|---------|-------------|
| **C**ommons | Infrastructure layer | Business-agnostic, cross-project reusable |
| **F**eatures | Feature modules | Domain-related business capabilities |
| **M**aster | Orchestration layer | Coordinates Features, manages business flow |
| **P**roduct | Delivery layer | Final product for users/customers |

### MoPolyrepo — Fusion of Multi-Repo

Not Monorepo. Not Polyrepo.

**MoPolyrepo** = Multi-Origin Polyrepo

- Each Product is an independent Git repository
- Shared CFM modules are reused via linking/referencing
- Maintains independent deployment flexibility without monolithic coupling

### Covenant — The Permission Contract of the AI Era

When AI is granted more and more generative power, humanity needs a clear **boundary contract**.

Covenant is not "specification", not "protocol" — it is **promise**:

- Defines module boundaries (what belongs to A, what belongs to B)
- Constrains AI's divergent thinking (balance between creativity and restraint)
- Supports version iteration (old covenant fades, new covenant takes effect)

> *Covenant is not a constraint for AI, but a promise to humanity.*

---

## Use Cases

| Scenario | How Haomo Helps |
|----------|-----------------|
| Open Source + Commercial dual delivery | Core stays pure, Product layer differentiates |
| Rapid project modeling | Assemble from existing modules, not from scratch |
| Multi-team collaboration | Clear module boundaries, independent evolution |
| AI-assisted programming | Covenant constrains boundaries, verification first |

---

## Philosophical Core

1. **Accumulate from seeds**: Every module should exist independently and be testable alone
2. **Defend boundaries**: Modules interact through explicit contracts, never crossing lines
3. **Compose freely**: Business changes, modules can be detached and replaced
4. **Trust AI responsibly**: Draw a clear line between AI's creativity and human control

---

## One-Line Summary

> **Haomo = CFM/P (how to divide) + MoPolyrepo (how to manage) + Covenant (how to agree)**

Beginning with tiny seeds. Achieving through modules. Trusted by covenant.

---

*Haomo is not a framework. It's a way of thinking.*
