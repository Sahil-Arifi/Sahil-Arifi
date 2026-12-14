# Sahil Arifi

I study Mathematics–Computer Science at UC San Diego. I started making small websites as a kid; now I build tools, games, and software systems that someone else can use. I'm looking for software engineering and ML internships.

[Portfolio](https://sahilarifi.com/) · [Email](mailto:sahil.arifi2006@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sahil-arifi-96a65a1bb/) · [Warby.fun](https://warby.fun/) · [Kinetic Lab demo](https://kinetic-lab.netlify.app/)

## Selected work

| Project | What I worked on | Stack and evidence |
| --- | --- | --- |
| [RAG Retrieval Bench](https://github.com/Sahil-Arifi/rag-retrieval-bench) | Compared BM25 with MiniLM and FAISS on SciFact, keeping per-query rankings and retrieval metrics so the tradeoffs are inspectable. | Python, SentenceTransformers, FAISS, BM25 · [Results](https://github.com/Sahil-Arifi/rag-retrieval-bench/tree/main/artifacts/scifact) |
| [Adaptive Inference Gateway](https://github.com/Sahil-Arifi/adaptive-inference-gateway) | Built bounded request queues, deadline-aware dynamic batching, backend parity checks, and throughput and latency benchmarks. | FastAPI, PyTorch, ONNX Runtime, Prometheus · [Benchmark](https://github.com/Sahil-Arifi/adaptive-inference-gateway/blob/main/artifacts/report.md) |
| [SplitGuard Vision](https://github.com/Sahil-Arifi/splitguard-vision) | Audited image datasets for exact and near-duplicate leakage and generated reviewable evidence before split repair. | Python, pHash, DINOv2, FAISS · [Code and report](https://github.com/Sahil-Arifi/splitguard-vision) |
| [Kinetic Lab](https://github.com/Sahil-Arifi/kinetic-lab) | Built a browser physics editor with a 120 Hz Rapier simulation in a Web Worker, guarded worker messages, and scene editing. The source also has tested gesture, drag mapping, and camera permission and cleanup code; webcam hand controls are not in the live editor. | TypeScript, React Three Fiber, Rapier · [Live editor](https://kinetic-lab.netlify.app/) |
| [Warby.fun](https://warby.fun/) | Built daily games with shared rounds and progress. The live site moves through interactive Word, Music, World, and Trivia scenes. I play it myself. | React, TypeScript, Firebase · [Live app](https://warby.fun/) (source private) |

I also work on a [local research application](https://sahilarifi.com/work/ethmoid-complexity) for reviewing ethmoid CT processing with a React/NiiVue interface and a Python/FastAPI pipeline. Its portfolio screenshots use an isolated synthetic test volume; clinical accuracy is unmeasured. The review app source and patient data remain private.

A separate [public DICOM conversion pilot](https://github.com/Sahil-Arifi/ethmoid-complexity-pipeline) covers DICOM-to-NIfTI conversion, independent geometry and HU checks, and synthetic tests. It does not contain the review app.

One of my first web projects is [Harmony](https://sahil-arifi.github.io/Harmony/), a keyboard toy that turns key presses into sounds and animated circles.

## Source in progress

[Opal Music Desktop](https://github.com/Sahil-Arifi/opal-music-desktop) is an unofficial Electron/React interface for YouTube Music. The public repository is a source snapshot; macOS build, sign-in, and playback are unverified. The [validation note](https://github.com/Sahil-Arifi/opal-music-desktop/blob/main/PUBLICATION.md) records what was checked.

The linked repositories include setup instructions, actual output, and the limits of each experiment.
