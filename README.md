<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ethan Pu — AI Researcher in LLM & Multimodal Algorithms" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/Research_Lab-antares--lab_v0.3-0F172A?style=flat-square&labelColor=2563EB&logo=pytorch&logoColor=white" alt="Antares Lab v0.3" /></a>
  <a href="https://github.com/vercel-labs/skills/pull/3109"><img src="https://img.shields.io/badge/Upstream-vercel--labs%2Fskills-0F172A?style=flat-square&labelColor=0284C7&logo=vercel&logoColor=white" alt="Upstream contributor to vercel-labs/skills" /></a>
  <a href="https://skills.sh/antares-ethan/diffseed"><img src="https://img.shields.io/badge/Skills-skills.sh_(3_live)-0F172A?style=flat-square&labelColor=4F46E5" alt="skills.sh" /></a>
  <a href="https://www.agensi.io/creators/ethan-pu"><img src="https://img.shields.io/badge/Agensi-Creator-0F172A?style=flat-square&labelColor=059669" alt="Agensi Creator" /></a>
  <a href="https://framedrop.cc"><img src="https://img.shields.io/badge/Studio-FrameDrop-0F172A?style=flat-square&labelColor=D97706" alt="FrameDrop" /></a>
  <a href="https://x.com/antares_ethan"><img src="https://img.shields.io/badge/X-@antares__ethan-0F172A?style=flat-square&labelColor=111827&logo=x&logoColor=white" alt="X @antares_ethan" /></a>
</p>

> **AI Researcher specializing in Large Language Models (LLMs) and Multimodal Algorithms**, with years of research and engineering across reasoning, vision-language understanding, model optimization, and generative modeling.  
> On GitHub, I publish **reproducible PyTorch optimization research (`antares-lab`)**, **local-first open-source artifacts**, and **composable Agent Skills** — evidence-driven, inspectable, and runnable without extra API keys.

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Research System Architecture — Foundation Models paired with Deterministic Local Verification" src="./assets/architecture-dark.svg" width="100%" />
</picture>

<br />

### Model Optimization Research Lab

<a href="https://github.com/antares-ethan/antares-lab"><strong>Antares Lab (v0.3)</strong></a> &nbsp;
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/PyTorch-CUDA_%7C_MPS_%7C_CPU-2563EB?style=flat-square" alt="PyTorch CUDA MPS CPU" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md"><img src="https://img.shields.io/badge/NSA_%C3%97_Sink--KIVI-18.2%C3%97_Decode_BW-0284C7?style=flat-square" alt="Native Sparse Attention x Sink-KIVI" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://img.shields.io/badge/Rec--Agent-RQ--VAE_%2B_Trie_%2B_GRPO-4F46E5?style=flat-square" alt="Generative Rec Agent" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-1E293B?style=flat-square" alt="MIT License" /></a>

Unified PyTorch research lab across **Inference Efficiency (`NSA` three-branch Native Sparse Attention + `Sink-KIVI` bit-packed KV quantization + `DivMerge` VLM token pruning)**, **RL Post-Training (`GRPOOptimizer` + Schulman-k3 KL)**, and an **End-to-End Generative Recommendation Agent (`RQ-VAE` Semantic IDs + Dynamic Prefix-Trie + Memory/Tools/Reflection + GRPO)** — with 134 verified tests and bilingual Architecture Blueprint RFCs (<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md">NSA</a> · <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md">Rec-Agent</a>).

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/sparse_attention_frontier.png" alt="Antares Lab Native Sparse Attention Scaling, NIAH Block-Boundary Retrieval and Joint NSA x Sink-KIVI Co-Design Frontier" width="100%" /></a><br />
      <sub><strong>Native Sparse Attention (NSA) × Sink-KIVI (v0.3):</strong> 3.92× batched decode speedup at S=4096 (5.34× active KV sparsity), 94.4% NIAH recall (+38.9 pp on block-boundary straddles vs Block Top-K), and 18.21× effective decode KV bandwidth reduction at G=64=l' (up to 31.36× at 2-bit).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/rec_agent_ablation.png" alt="Antares Lab End-to-End Generative Recommendation Agent GRPO Curve and 5-System Ablation" width="100%" /></a><br />
      <sub><strong>Generative Rec-Agent (RQ-VAE + Trie + GRPO):</strong> +75% NDCG@10 over SFT+Trie (0.496), 100% hard constraint compliance, 81% cold-start recall at 20.2 ms median latency.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/antares-lab"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/kv_quant_codesign.png" alt="Antares Lab Sink-KIVI Asymmetric KV Quantization and DivMerge Co-Design Frontier" width="100%" /></a><br />
      <sub><strong>Sink-KIVI × DivMerge Co-Design:</strong> 12.56× KV compression &amp; 3.04× prefill speedup at 0.9991 cosine (Pareto sweet spot), up to 20.21× KV reduction (−95.1%).</sub>
    </td>
  </tr>
</table>

<br />

### Selected Open-Source Artifacts

MIT-licensed, local-first tools built around **reproducible visual evidence** — interactive browser demos, shrunk counterexamples, and self-contained offline reports.

<a href="https://github.com/antares-ethan/turndrill"><strong>TurnDrill</strong></a> &nbsp;
<a href="https://www.npmjs.com/package/turndrill"><img src="https://img.shields.io/badge/npm-0.1.1-CB3837?style=flat-square&amp;logo=npm" alt="TurnDrill 0.1.1 on npm" /></a>
<a href="https://antares-ethan.github.io/turndrill/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="TurnDrill Live Demo" /></a>
<a href="https://github.com/antares-ethan/turndrill/releases/tag/v0.1.1"><img src="https://img.shields.io/badge/Release-v0.1.1-2563EB?style=flat-square" alt="TurnDrill v0.1.1" /></a>

**Your agent failed. Did your client report success?** TurnDrill replays six synthetic Codex app-server cases locally. With **Node.js 22+**, expect **6 PASS** lines from the sample client. No API key or model calls.

```sh
npx --yes turndrill@0.1.1 demo
```

[**See the false success and compare the fix →**](https://antares-ethan.github.io/turndrill/) · [GitHub](https://github.com/antares-ethan/turndrill) · [Matrix preview](https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/preview.png)

<a href="https://antares-ethan.github.io/turndrill/"><img src="https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/turn-check.gif" alt="A failed turn appears as completed in the faulty client. The healthy client reports failed, then completes the next turn." width="560" /></a><br />
<sub>Sample clients in a separate check of the same failed turn. Only the healthy client reports the failure correctly.</sub>

<table>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://github.com/antares-ethan/whichbyte"><strong>WhichByte</strong></a> &nbsp; <a href="https://github.com/antares-ethan/whichbyte/releases/tag/v0.1.0"><sub>v0.1.0</sub></a><br /><br />
      Find numeric fields in binary files by example. Test a new file, then export a Python or JavaScript reader.<br /><br />
      <a href="https://antares-ethan.github.io/whichbyte/"><strong>Which bytes store a PNG’s width? →</strong></a>
    </td>
    <td width="50%" valign="middle">
      <img src="https://raw.githubusercontent.com/antares-ethan/whichbyte/v0.1.0/assets/whichbyte.gif" alt="Two square PNGs match at two offsets. A rectangle reveals which offset reads width and which reads height." width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/diffseed"><strong>DiffSeed</strong></a><br />
      <a href="https://antares-ethan.github.io/diffseed/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="DiffSeed Live Demo" /></a>
      <a href="https://skills.sh/antares-ethan/diffseed"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="DiffSeed on skills.sh" /></a>
      <a href="https://www.agensi.io/creators/ethan-pu"><img src="https://img.shields.io/badge/Agensi-059669?style=flat-square" alt="DiffSeed on Agensi" /></a>
      <img src="https://img.shields.io/badge/Python_%C2%B7_JS%2FTS-1E293B?style=flat-square" alt="Python JS TS" /><br />
      <sub>Compare a function before and after an LLM refactor, shrink a reproducible counterexample, and export a standalone regression test.</sub><br /><br />
      <a href="https://antares-ethan.github.io/diffseed/"><img src="https://raw.githubusercontent.com/antares-ethan/diffseed/main/docs/demo-en.gif" alt="DiffSeed counterexample shrinking demo" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/tweenprint"><strong>TweenPrint</strong></a><br />
      <a href="https://antares-ethan.github.io/tweenprint/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="TweenPrint Live Demo" /></a>
      <a href="https://skills.sh/antares-ethan/tweenprint"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="TweenPrint on skills.sh" /></a>
      <a href="https://www.agensi.io/creators/ethan-pu"><img src="https://img.shields.io/badge/Agensi-059669?style=flat-square" alt="TweenPrint on Agensi" /></a>
      <img src="https://img.shields.io/badge/Python_%C2%B7_CV_%C2%B7_CSS-1E293B?style=flat-square" alt="Python CV CSS" /><br />
      <sub>Measure UI motion from a local screen recording and reconstruct editable CSS keyframes with a scrubbable side-by-side replay.</sub><br /><br />
      <a href="https://antares-ethan.github.io/tweenprint/"><img src="https://raw.githubusercontent.com/antares-ethan/tweenprint/main/docs/demo-en.gif" alt="TweenPrint motion reconstruction demo" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/clickmend"><strong>ClickMend</strong></a><br />
      <a href="https://antares-ethan.github.io/clickmend/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="ClickMend Live Demo" /></a>
      <a href="https://skills.sh/antares-ethan/clickmend"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="ClickMend on skills.sh" /></a>
      <a href="https://www.agensi.io/skills/clickmend-fix-outdated-tutorials-with-screenshots"><img src="https://img.shields.io/badge/Agensi-059669?style=flat-square" alt="ClickMend on Agensi" /></a>
      <img src="https://img.shields.io/badge/Python_%C2%B7_VLM-1E293B?style=flat-square" alt="Python VLM" /><br />
      <sub>Ground a stale tutorial step against your current screenshot to pinpoint the moved control, explain access gates, or ask for the missing view.</sub><br /><br />
      <a href="https://antares-ethan.github.io/clickmend/"><img src="https://raw.githubusercontent.com/antares-ethan/clickmend/main/docs/clickmend-en.gif" alt="ClickMend multimodal tutorial grounding demo" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/pullplug"><strong>Pullplug</strong></a><br />
      <a href="https://antares-ethan.github.io/pullplug/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="Pullplug Live Demo" /></a>
      <img src="https://img.shields.io/badge/TypeScript_%C2%B7_Playwright-1E293B?style=flat-square" alt="TypeScript Playwright" />
      <img src="https://img.shields.io/badge/Zero_Cloud_CLI-334155?style=flat-square" alt="Zero Cloud CLI" /><br />
      <sub>Cut off one external origin at a time in local Chromium and inspect visual and interactive regressions side by side.</sub><br /><br />
      <a href="https://antares-ethan.github.io/pullplug/"><img src="https://raw.githubusercontent.com/antares-ethan/pullplug/main/docs/demo.gif" alt="Pullplug dependency fault-injection demo" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://github.com/antares-ethan/patchtidy"><strong>PatchTidy</strong></a> &nbsp; <a href="https://github.com/antares-ethan/patchtidy/releases/tag/v0.1.0"><sub>v0.1.0</sub></a><br /><br />
      Two tests pass locally. One fails on the staged change. This Agent Skill checks the patch you intend to ship and verifies small fixes when asked.<br /><br />
      <a href="https://antares-ethan.github.io/patchtidy/"><strong>Find the extra day →</strong></a> &nbsp; <a href="https://github.com/antares-ethan/patchtidy/blob/v0.1.0/EXAMPLES.md"><sub>Worked examples</sub></a>
    </td>
    <td width="50%" valign="middle">
      <a href="https://antares-ethan.github.io/patchtidy/"><img src="https://raw.githubusercontent.com/antares-ethan/patchtidy/v0.1.0/docs/patchtidy.gif" alt="PatchTidy compares three snapshots. Only the staged change includes the end day." width="100%" /></a>
    </td>
  </tr>
</table>

**Install directly into Codex or Claude Code:**

```sh
npx skills add antares-ethan/diffseed --skill diffseed
npx skills add antares-ethan/tweenprint --skill tweenprint
npx skills add antares-ethan/clickmend --skill clickmend
npx skills add antares-ethan/patchtidy --skill patchtidy
```

<details>
  <summary><strong>Try Pullplug locally in one command (no global install)</strong></summary>

```sh
npx --yes https://github.com/antares-ethan/pullplug/releases/download/v0.1.0/pullplug-0.1.0.tgz demo
```

</details>

---

### Upstream Open-Source & Applied Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Upstream Contributions</strong><br /><br />
      • <a href="https://github.com/vercel-labs/skills/pull/3109"><strong>vercel-labs/skills#3109</strong></a> <code>Merged</code> — Fixed telemetry opt-out leaking GitHub visibility lookups during <code>skills.sh</code> pack installs (TypeScript).<br /><br />
      • Active contributor across open AI/LLM tooling, Agent Skills, and multi-agent developer environments.
    </td>
    <td width="50%" valign="top">
      <strong>Applied Generative Products</strong><br /><br />
      • <a href="https://framedrop.cc"><strong>FrameDrop</strong></a> — 64+ multi-device 5K/6K Apple wallpaper editions across 17 collections, native macOS <code>.heic</code> Day &amp; Night dynamic wallpapers, <a href="https://framedrop.cc/check/">Lock Screen Safe-Zone Lab</a> &amp; <a href="https://framedrop.cc/shortcuts/">iOS Shortcuts</a>.<br /><br />
      • <a href="https://studio.framedrop.cc"><strong>FrameDrop Studio</strong></a> — Automated device mockup &amp; lossless 5-ratio print packager.<br /><br />
      • <strong>Native macOS AI Workbench</strong> <em>(in research)</em> — Local-first launcher, OCR clipboard &amp; Swift 6 agent workbench.
    </td>
  </tr>
</table>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="Evidence over heuristics · Deterministic local verification · Open MIT artifacts" src="./assets/footer-dark.svg" width="100%" />
</picture>
