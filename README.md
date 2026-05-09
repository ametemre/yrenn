# Yrenn — Front Door

> **You're at the routing repository.** This is *not* the architecture, and *not* the implementation. It exists so that visitors searching for "yrenn" land somewhere coherent rather than on a 404.

---

## Pick the right door

| If you are… | Go to |
|---|---|
| 🧪 **Researcher / Reader** — you want to understand the architecture, cite it, or evaluate it against your own system | **[ametemre/cognitive-rag-architecture](https://github.com/ametemre/cognitive-rag-architecture)** — formal spec; CC-BY-SA-4.0 docs + Apache-2.0 code; DOI pending |
| 🛠️ **Operator / Engineer** — you want to run a deployment of this architecture | The **architecture spec** above is sufficient to implement your own. Yrenn (the reference implementation) is not openly distributed. |
| 🔐 **Security researcher** — you found something | See the public spec's [`SECURITY.md`](https://github.com/ametemre/cognitive-rag-architecture/blob/main/SECURITY.md). For the implementation specifically, follow §5 ("Reference Implementation Access") on the same page. |
| 🤝 **Potential collaborator** — academic, regulatory, security review | Contact channel in [`CITATION.cff`](https://github.com/ametemre/cognitive-rag-architecture/blob/main/CITATION.cff) of the public spec. |
| 🚪 **Just curious** — "what is this whole thing?" | Read the **public spec's [README](https://github.com/ametemre/cognitive-rag-architecture#readme)** — it answers the "what" in two minutes. |

If none of those fit, you probably weren't looking for this repo. That is fine.

---

## What is Yrenn (one paragraph)

Yrenn is the reference implementation of the **Cognitive RAG Architecture** — a five-layer cognitive organism (Perception, Memory, Reasoning, Action, Meta-cognition) where Retrieval-Augmented Generation is *one organ* inside Layer 2 (Memory) rather than the whole system. The implementation operates against live brokerage execution, key-bearing organ ("WhiteBunny") with three monopolies (key custody, git authority, identity-channel arbitration), and a five-discipline operational posture (frozen contract, D14 no-periodic-IO, D17 source-unique-naming, ModelEvolve, dual authority).

The **architecture** is published openly. The **implementation** is private. That asymmetry is deliberate; the public spec explains why.

---

## Why this repo exists

Three reasons:

1. **Search hygiene.** "Yrenn" should land somewhere coherent on GitHub.
2. **Front-door doctrine.** A visitor classification (researcher / operator / security / collaborator / curious) needs a routing layer. This repo *is* that layer.
3. **Sovereignty / discipline transparency.** The architecture's governance (dual authority, RE Council, frozen contract) is published; this repo signals that visiting the implementation requires going through the public spec first.

---

## What this repo does NOT contain

- Implementation code (private)
- Broker integration patterns (private)
- API keys, credentials, MCP tokens (never anywhere public)
- Strategy parameters (private)
- Audit-store records (private)
- Internal hostnames or tunnel endpoints (private)

If you find any of those *here*, it is a leak; please report via the public spec's [`SECURITY.md`](https://github.com/ametemre/cognitive-rag-architecture/blob/main/SECURITY.md).

---

## License

This `README.md` is licensed `CC-BY-SA-4.0` (consistent with the public spec's documentation license). The architectural patterns referenced are governed by their respective licenses in the public spec repo. The implementation (Yrenn) is **proprietary** and not licensed for public use.

---

## Cite

If you cite "Yrenn" in research, please cite the **public spec** ([CITATION.cff](https://github.com/ametemre/cognitive-rag-architecture/blob/main/CITATION.cff)), not this front-door repo. This repo is operational hygiene, not a citable artifact.
