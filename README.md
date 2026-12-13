# Serving Stack Decision Tool

A single-file interactive page that recommends an LLM serving stack (engine, orchestration, runtime configuration) for a workload, and explains the reasoning.

**[Live demo](https://rohitrvd.github.io/serving-stack-decision-tool/)**

**Scores are the author's judgment, not benchmarks.** Use it to structure a decision, then benchmark on your own traffic.

## Use it

Open the [live demo](https://rohitrvd.github.io/serving-stack-decision-tool/), or download `serving-stack-decision-tool.html` and open it in a browser. There is no backend and nothing to install, and your inputs are not sent anywhere.

Start from one of the presets (illustrative scenarios, not real data) or answer the intake questions. Unchanged fields are labelled "assumed".

## What it covers

vLLM, SGLang, TensorRT-LLM, TGI (ruled out, archived), llama.cpp / Ollama and managed APIs. Results can be exported as JSON or Markdown.

## Updating the rules

Engines change quickly. Scores, weights, hard constraints, presets, hardware figures and evidence are in the JSON block with id `rules` near the top of the HTML file. The "Edit rules" tab applies changes for the current session only.

Rules last verified: **2026-12-12**.

## Known limits

- Capacity estimates are order-of-magnitude, based on a rough KV cache size heuristic.
- Accelerator specifications are approximate and not re-verified.
- Some configuration flags are unverified. Check each engine's `--help` and current docs.
- Some evidence links were not re-opened. The Evidence tab shows which.
- Not modelled: cost, embeddings, rerankers, image or video generation, speech, RL rollouts.

## License

MIT. See [LICENSE](LICENSE).
