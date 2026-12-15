<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ethan Pu — AI Researcher in LLM & Multimodal Algorithms" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/Research_Lab-antares--lab-0F172A?style=flat-square&labelColor=2563EB&logo=pytorch&logoColor=white" alt="Antares Lab" /></a>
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

<a href="https://github.com/antares-ethan/antares-lab"><strong>Antares Lab</strong></a> &nbsp;
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/PyTorch-CUDA_%7C_MPS_%7C_CPU-2563EB?style=flat-square" alt="PyTorch CUDA MPS CPU" /></a>
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/DivMerge-3.01%C3%97_E2E_%C2%B7_%E2%88%9275%25_KV-0284C7?style=flat-square" alt="DivMerge 3.01x E2E" /></a>
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/Decision-GRPO_Core-4F46E5?style=flat-square" alt="GRPO Core" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-1E293B?style=flat-square" alt="MIT License" /></a>

Dual-track open-source research codebase for **Generative Model Efficiency (`generative/`)** and **RL Post-Training (`decision/`)**, runnable out of the box on Apple Silicon MPS and ready for CUDA A100/H100 ablations. Flagship v0.1 **`DivMerge`** pairs batched saliency × cosine-diversity (MMR) anchor selection with weighted residual token merging — delivering **3.01× E2E speedup (`3.81×` prefill, −75% KV cache)** at **0.9998 pooled / 0.9972 query-attention cosine fidelity** (`N=1024`, Apple M5 MPS) alongside a drop-in HuggingFace VLM hook and verified **GRPO** critic-free policy optimization core.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/antares-lab"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/pareto_frontier.png" alt="Antares Lab DivMerge Speedup-Fidelity Pareto Frontier" width="100%" /></a><br />
      <sub><strong>Speedup–Fidelity Pareto (N=1024, Apple M5 MPS):</strong> 3.01× E2E speedup at 75% pruning with 3.1× lower query error vs. AttentionSaliency.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/antares-lab"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/token_retention_map.png" alt="Antares Lab 2D Spatial Patch Retention and Residual Merge Map" width="100%" /></a><br />
      <sub><strong>2D Spatial Retention &amp; Residual Merge (24×24, 50%):</strong> 100% foreground recall while folding pruned background mass into high-mass anchors.</sub>
    </td>
  </tr>
</table>

<br />

### Selected Open-Source Artifacts

MIT-licensed, local-first tools built around **reproducible visual evidence** — interactive browser demos, shrunk counterexamples, and self-contained offline reports.

<table>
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
</table>

**Install directly into Codex or Claude Code:**

```sh
npx skills add antares-ethan/diffseed --skill diffseed
npx skills add antares-ethan/tweenprint --skill tweenprint
npx skills add antares-ethan/clickmend --skill clickmend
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
