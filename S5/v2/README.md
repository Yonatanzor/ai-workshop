# Session 5 v2 — AI and the Literature (alternate: gene regulation + NotebookLM)

**Type:** 90-minute session  
**Audience:** First-semester MD-PhD students  
**Data tier:** Tier 1 (published papers, public tools — NotebookLM)

---

## About this version

This is an **alternate run** of Session 5 that uses a different corpus and a different AI tool from the canonical version.

| Version | Corpus | Tool | Focus |
|---------|--------|------|-------|
| **v1** (main folder) | 7 immunotherapy trials (dMMR endometrial cancer) | TF-IDF RAG pipeline built in Python | Building a retrieval pipeline from scratch; understanding chunking and retrieval failure |
| **v2** (this folder) | 4 gene-regulation landmark papers | NotebookLM | Using a black-box AI reader; understanding what a model can and cannot infer across papers |

Use v2 when you want to stay closer to molecular biology, when students are not ready to write Python yet, or when you want to contrast a hand-built pipeline (v1) with a commercial AI reader (v2).

---

## The corpus

Four landmark papers in gene regulation:

| Paper | Why it's here |
|-------|--------------|
| Lambert et al., *Cell* 2018 | Comprehensive human TF census — reference for the field |
| Lupiáñez et al., *Cell* 2015 | TAD disruption and limb malformations — 3D genome organisation |
| Sabari et al., *Science* 2018 | Transcriptional condensates — phase separation at super-enhancers |
| Takahashi & Yamanaka, *Cell* 2006 | iPSC reprogramming — transcription factors rewriting cell identity |

**Question for the session:**  
> These four papers span 12 years. What single conceptual thread connects them, and what does each one add that the previous one could not have shown?

---

## Learning outcomes

- Use NotebookLM to synthesise across multiple primary papers
- Identify what a black-box AI reader adds and what it misses versus a hand-built pipeline
- Audit cross-paper claims: does the model's synthesis reflect what the papers actually say, or does it hallucinate connections?

---

## Session structure

| Time | Activity |
|------|---------|
| 0–10 min | The corpus, the question, the tool |
| 10–40 min | Groups upload papers to NotebookLM; generate a synthesis of the conceptual thread |
| 40–70 min | Each group interrogates the synthesis: find one claim it got right, one it got wrong, one it missed entirely |
| 70–90 min | Share findings; compare with what a hand-built pipeline (v1) would and wouldn't catch |

---

## Materials

| File | Description |
|------|-------------|
| [`Session_5_RAG_v3.pptx`](Session_5_RAG_v3.pptx) | Session slides (v2) |
| [`Session_5_Model_Alone.ipynb`](Session_5_Model_Alone.ipynb) | Optional notebook: query a model directly (no retrieval) as a baseline comparison |
| [`Session_5_papers.zip`](Session_5_papers.zip) | All four papers as a zip for easy upload to NotebookLM |
| [`Gene_Control_Reader_MD_PhD.docx`](Gene_Control_Reader_MD_PhD.docx) | Guided-reading scaffold — one question per paper before the session |
| [`Lambert et al., Cell 2018.pdf`](Lambert%20et%20al.,%20Cell%202018.pdf) | Paper 1 |
| [`Lupiáñez et al., Cell 2015.pdf`](Lupiáñez%20et%20al.,%20Cell%202015.pdf) | Paper 2 |
| [`Sabari et al., Science 2018.pdf`](Sabari%20et%20al.,%20Science%202018.pdf) | Paper 3 |
| [`Takahashi & Yamanaka, Cell 2006.pdf`](Takahashi%20&%20Yamanaka,%20Cell%202006.pdf) | Paper 4 |

> **Copyright notice:** These PDFs are shared for in-class educational use only and remain under their publishers' copyright. Access them through your institutional library.

---

## Critical-thinking challenge

After the NotebookLM synthesis, each group picks one cross-paper claim the model made and traces it back to the two papers it supposedly connects. They answer: does each paper actually say what the model attributed to it, or did the model construct a plausible-sounding connection that neither paper makes?
