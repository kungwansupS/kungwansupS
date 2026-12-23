# Kungwansup Saelee

Backend and AI developer in Chiang Mai, Thailand. I make Thai documents usable in software: repairing the text that PDFs break, splitting it for search, and building the RAG and OCR services on top. I delivered the registrar RAG chatbot for the Chiang Mai University (CMU) Registration Office.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="840" alt="A Thai sentence whose tone marks were lost in a PDF, the same sentence repaired, then cut in two where the first sentence ends.">
</picture>

## Try it

**[อักษรา (Aksara)](https://kungwansups.github.io/aksara/)** converts a Thai PDF to Word in your browser. It is free, needs no sign-up, and never uploads your file.

## Open source

- **[thainorm](https://github.com/kungwansupS/thainorm)** repairs Thai text broken by PDFs, old encodings and OCR. It has no dependencies. Its [holdout test](https://github.com/kungwansupS/thainorm/blob/main/docs/HOLDOUT.md) covers 55,259 cases, with no change to the 36,311 that must stay as they are.
- **[thaichunk](https://github.com/kungwansupS/thaichunk)** splits Thai documents into chunks for RAG. On held-out text, 60–66% of its cuts land on a real sentence end, against 34–41% for LangChain's recursive splitter.
- **[lanescore](https://github.com/kungwansupS/lanescore)** shows why a hybrid search pushes the right answer down when it adds scores of different scales, and what RRF or min-max fusion would do instead.
- **[TracePolicyKit](https://github.com/kungwansupS/TracePolicyKit)** turns the recorded tool calls of an AI agent into a least-privilege policy, in YAML or Rego for OPA, and tests it against simulated attacks.

## Delivered work

The code for both is private.

- **CMU Registrar RAG Chatbot** answers questions from the Registration Office's PDF documents. It has a custom retrieval pipeline, OCR for scanned pages, Thai word segmentation, switchable reranking, a provider-agnostic LLM layer and an admin dashboard.<br>
  <sub>FastAPI, Qdrant, BGE-M3 (ONNX), PostgreSQL, Redis, React</sub>
- **Homework Grading System**, a team project: a handwritten student-ID OCR model, plus the class roster and data layer.<br>
  <sub>PyTorch, Flask-RESTX, SQLAlchemy, PostgreSQL</sub>

## Stack

**Backend:** Python, FastAPI, Flask-RESTX, PostgreSQL, Redis, Docker<br>
**AI and ML:** RAG, Qdrant, BGE-M3, ONNX, PyTorch, OpenCV, YOLO, PyThaiNLP<br>
**Also:** JavaScript, React, Java, C++

## Contact

[Kungwansup@gmail.com](mailto:Kungwansup@gmail.com)
