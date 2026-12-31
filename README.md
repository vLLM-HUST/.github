# vLLM-HUST Organization Profile

[vLLM-HUST](https://vllm-hust.sage.org.ai/) is maintained by the [Shuhao Zhang Research Group](https://me.sage.org.ai/team.html#research-group) at Huazhong University of Science and Technology (HUST, CGCL) in Wuhan, China and open-source contributors.

[华中科技大学张书豪课题组](https://lab.sage.org.ai/#hust)与社区共同维护 vLLM-HUST，开展昇腾适配、插件开发和性能评测。课题组的大模型推理系统研究包括 [BidKV](https://me.sage.org.ai/team.html#bidkv)（SC 2026，KV 缓存调度）和 [LatchMoE](https://me.sage.org.ai/team.html#latchmoe)（MoE 专家权重卸载）。

[大模型推理系统专题](https://me.sage.org.ai/llm-inference/) · [LLM inference systems at HUST](https://me.sage.org.ai/llm-inference/en/)

This repository powers the public GitHub organization profile for `vLLM-HUST`.

The content shown on the organization homepage lives in [profile/README.md](profile/README.md).

## Purpose

- present a clear overview of the repository landscape under `vLLM-HUST`
- explain how the runtime, plugin, quantization, Triton compiler, performance analyzer, AI tooling, benchmark, website, and docs repos fit together
- provide one stable landing page for contributors and users entering the workspace
- provide shared community health defaults for repositories that do not override them locally

## Repository Layout

- `profile/README.md`: the rendered GitHub organization homepage
- `.github/`: default issue templates and pull request template
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`: shared community health files
- `scripts/update_contributor_leaderboard.py`: maintenance automation for structured contributor metadata
- `profile/core_contributors.json`: contributor data for website and snapshot rendering; the public profile stays compact

## Scope Boundaries

This repository should stay narrowly focused on organization profile content and shared community health defaults.

Keep the following in sibling repositories instead:

- website pages, landing-page experiments, or published static assets in `vllm-hust-website`
- benchmark export logic and leaderboard data generation in `vllm-hust-benchmark`
- operational notes, meeting records, and internal process documents in `vllm-hust-docs`
- hardware-specific plugin or compiler code in `vllm-ascend-hust` or `triton-ascend-hust`
- AI development tooling and adapter code in `claude-code-hust`

## Notes

- organization profile rendering uses the special GitHub path `profile/README.md`
- GitHub Actions automation should avoid assuming local sibling checkouts or SSH deploy keys
- this repository is intended to stay lightweight and documentation-first by default
