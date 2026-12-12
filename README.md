<a href="https://epsilon006.github.io/">
  <img src="./studio.jpg" width="100%" alt="Epsilon006 — AI systems, under the hood. Agent runtimes and inference infrastructure.">
</a>

<p align="center">
  <a href="https://epsilon006.github.io/"><strong>Personal site ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Epsilon006/engineering-notes">Engineering notes</a>
  &nbsp; · &nbsp;
  <a href="https://epsilon006.github.io/rain.html">Rain room</a>
</p>

I’m **Epsilon006**, an AI systems engineer. I investigate how agents lose tool results during concurrent updates and why inference servers accept requests they can’t finish. I try to turn each failure into a small, repeatable test.

## From 16 GPUs to a 4 MiB KV cache

A TensorRT-LLM user reported a crash on 16 GPUs. I reproduced the same page-index exception on **one RTX 5080** with a **4 MiB KV pool** and no model weights.

My first patch made the exception disappear. The allocation still failed. That led me to the request admission check, where the server can reject a request before it exhausts the available cache.

[Read the investigation](https://github.com/Epsilon006/engineering-notes/blob/main/tensorrt-llm/issue-21470/README.md) · [Proposed fix in NVIDIA TensorRT-LLM #21720](https://github.com/NVIDIA/TensorRT-LLM/pull/21720)

## Open source

### Merged contributions

- **[Aegra #770](https://github.com/aegra/aegra/pull/770)** — Reject invalid namespace labels and unsupported filter operators at the store API boundary.
- **[LiveKit Agents #7905](https://github.com/livekit/agents/pull/7905)** — Serialize concurrent context updates so a stale snapshot can’t discard an acknowledged tool result.
- **[Aegra #594](https://github.com/aegra/aegra/pull/594)** — Support object-form graph entries in configuration files.

### Other proposals

- **[Aegra #806](https://github.com/aegra/aegra/pull/806)** — Recheck authorization in the database write itself. The patch includes three PostgreSQL regression tests.
- **[TensorRT-LLM #20682](https://github.com/NVIDIA/TensorRT-LLM/pull/20682)** — Preserve pre-sampled video frames and their source timestamps in Qwen3-VL.

[All pull requests ↗](https://github.com/pulls?q=is%3Apr+author%3AEpsilon006)
