# edge-infer-eu

EU rebrand of ggml-org/llama.cpp, LLM inference in C/C++.

- Upstream: https://github.com/ggml-org/llama.cpp
- Licence: MIT. Permissive, so a closed rebrand is allowed. The upstream LICENSE
  file stays and is not changed.
- What we add: this note, a CPU-only server Dockerfile, the EU naming.
- Why it matters to us: this is the serving path for our own small fine-tunes
  (Track 11). A GGUF from a 1.7B model runs on a plain CPU box, so a client can
  keep the model on their own hardware.
