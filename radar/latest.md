# Radar · Wed 09 Dec 2026

_17 new items, about 8 minutes. Nothing here has been shown before._

**Deadlines:** [COMSNETS 2027 conference, Bengaluru](https://www.comsnets.org/) in 27 days (05 Jan) · [NCC 2027 at IISc Bengaluru](https://ece.iisc.ac.in/~ncc2027/) in 70 days (17 Feb)

## New papers on your topics

1. **[Blaze: Portable ML Compilation From Plain Loops for Humans and Agents](https://arxiv.org/abs/2612.13627)**: Machine learning operators are simple mathematical loops, yet fast execution depends on hardware-specific memory hierarchies, matrix instructions, and thread synchronization. _(Edge AI, pruning, quantization)_
2. **[Query-Aware Layer Pruning for On-Device Video VLMs](https://arxiv.org/abs/2612.12571)**: Video vision-language models (VLMs) process a massive number of visual tokens per decoder layer, which hinders their deployment on resource-limited embedded devices. _(Edge AI, pruning, quantization)_
3. **[Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents](https://arxiv.org/abs/2612.12523)**: Attaching large Model Context Protocol (MCP) or SDK tool catalogs (60-443+ schemas) directly to LLM agents inflates prompt length by up to 124k tokens per request, collapses tool selection accuracy on _(Edge AI, pruning, quantization)_
4. **[From Offline Pretraining to In-Situ Adaptation: Feedback Control Optimizer for Spiking Neural Networks](https://arxiv.org/abs/2612.13175)**: Biologically inspired spiking neural networks (SNNs), combined with neuromorphic hardware, offer a promising route toward low-power, event-based computation. _(Edge AI, pruning, quantization)_
5. **[XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression](https://arxiv.org/abs/2612.12789)**: GPU-accelerated scientific simulations produce massive particle datasets in device memory, making data movement and storage major output bottlenecks. _(Edge AI, pruning, quantization)_
6. **[CLW-HFL: Task-Decomposed Hierarchical Federated Learning for Privacy-Preserving Network Intrusion Detection](https://arxiv.org/abs/2612.09677)**: Accurate cyberattack classification is central to network security, yet centralized machine learning requires transmitting sensitive traffic logs to a single server, creating privacy and bandwidth ris _(Federated learning: vehicles, edge, communication)_
7. **[LyCodec: Scaling Neural Audio Codecs for High-Bitrate Music Streaming with Coordinated Band Modeling](https://arxiv.org/abs/2612.08872)**: Neural audio codecs perform well at low bitrates, but scaling them to high-bitrate music remains underexplored: additional RVQ stages may exhibit poor utilization and provide diminishing reconstructio _(Edge AI, pruning, quantization)_

## Trending in AI research today

- **[WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://huggingface.co/papers/2612.11702)** · 77 upvotes: Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world mode _(matches: llm, agent)_
- **[ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://huggingface.co/papers/2612.09310)** · 69 upvotes: On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. _(matches: distillation)_
- **[ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training](https://huggingface.co/papers/2612.09708)** · 68 upvotes: We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. _(matches: quantiz, distillation)_
- **[LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://huggingface.co/papers/2612.11533)** · 68 upvotes: Looped Transformers achieve strong performance with compact parameter sizes by repeatedly applying a shared stack of Transformer blocks across recurrent depths. _(matches: llm, transformer)_
- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://huggingface.co/papers/2612.05657)** · 63 upvotes: Every coding agent runs a model inside a harness, yet we lack a principled understanding of what the harness adds and which of its components matter. _(matches: agent)_

## Rising repos (created in the last 14 days)

- **[NVlabs/nanolize](https://github.com/NVlabs/nanolize)** · 628 stars · Python: Nanolize any repository into a nano one. Half the code, and preserve all (selected) behaviors.     Discord: https://discord.com/invite/dfVuTAB4GD

## Worth reading on Hacker News

- **[Local LLM development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/)** · 407 points, [357 comments](https://news.ycombinator.com/item?id=50806994)
- **[Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html)** · 391 points, [154 comments](https://news.ycombinator.com/item?id=50813672)
- **[Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)** · 1133 points, [523 comments](https://news.ycombinator.com/item?id=50810966)
- **[The EU is sneaking Chat Control through the backdoor](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance)** · 963 points, [413 comments](https://news.ycombinator.com/item?id=50810882)

---
Sources: arXiv ok · Hugging Face ok · Hacker News ok · GitHub ok. Edit topics in `radar/config.json`.
