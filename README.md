<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ethan Pu — Creator of Oltan · AI Systems Researcher focused on Coding Agent Reliability" src="./assets/banner-light.svg" width="100%" />
</picture>

**Creator of Oltan** — building local-first software *crafted for the AI era* (*with AI on board, you stay at the helm*).

I’m also an AI systems researcher focused on **coding agent reliability**. I build open-source tools to catch failures that look like success, and run [reproducible experiments](https://github.com/antares-ethan/antares-lab) on efficient inference for language and multimodal models.

## When a coding agent fails, does the client notice?

In one [TurnDrill](https://github.com/antares-ethan/turndrill) replay, the agent’s final event says `failed`. An older version of `codex-acp` replies with `end_turn`, signaling success. The fixed version reports the error (`-32603`).

[**Compare the two responses →**](https://antares-ethan.github.io/turndrill/) (first row, `internalServerError`).

The demo runs six synthetic Codex app-server traces against a bundled sample client. With **Node.js 22+**, expect **6 PASS** lines. The replay needs no API key or model calls.

```sh
npx --yes turndrill@0.1.1 demo
```

[GitHub](https://github.com/antares-ethan/turndrill) · [npm 0.1.1](https://www.npmjs.com/package/turndrill) · [Release v0.1.1](https://github.com/antares-ethan/turndrill/releases/tag/v0.1.1) · [Matrix preview](https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/preview.png)

<a href="https://antares-ethan.github.io/turndrill/"><img src="https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/turn-check.gif" alt="A failed turn appears as completed in the faulty client. The healthy client reports failed, then completes the next turn." width="560" /></a><br />
<sub>Faulty and healthy sample clients checked against the same synthetic failed turn. The faulty client reports completion, while the healthy client reports the failure and completes the next turn.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Research map showing parallel tracks for Coding Agent Reliability (TurnDrill, DiffSeed, PatchTidy) and Model Experiments (Antares Lab)" src="./assets/architecture-light.svg" width="100%" />
</picture>

## Checking code changes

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
      <a href="https://github.com/antares-ethan/patchtidy"><strong>PatchTidy</strong></a> &nbsp; <a href="https://github.com/antares-ethan/patchtidy/releases/tag/v0.1.0"><sub>v0.1.0</sub></a><br />
      <a href="https://antares-ethan.github.io/patchtidy/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="PatchTidy Live Demo" /></a><br />
      <sub>Two tests pass locally while one fails on the staged change. This Agent Skill checks the staged patch you intend to ship and verifies small fixes when asked.</sub><br /><br />
      <a href="https://antares-ethan.github.io/patchtidy/"><img src="https://raw.githubusercontent.com/antares-ethan/patchtidy/v0.1.0/docs/patchtidy.gif" alt="PatchTidy compares three snapshots. Only the staged change includes the end day." width="100%" /></a><br />
      <sub><a href="https://antares-ethan.github.io/patchtidy/">Find the extra day →</a> · <a href="https://github.com/antares-ethan/patchtidy/blob/v0.1.0/EXAMPLES.md">Worked examples</a></sub>
    </td>
  </tr>
</table>

**Merged upstream contributions:**
- [`stablyai/orca#68672`](https://github.com/stablyai/orca/pull/68672) — hardened terminal session resume detection across subshells, brace groups, shell negation, and `sudo` value flags.
- [`vercel-labs/skills#3109`](https://github.com/vercel-labs/skills/pull/3109) — prevented a GitHub visibility check from firing when users opt out of telemetry.

## Reproducible model optimization

<a href="https://github.com/antares-ethan/antares-lab"><strong>Antares Lab</strong></a> (<code>v0.5</code> snapshot) &nbsp;
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/PyTorch-CUDA_%7C_MPS_%7C_CPU-2563EB?style=flat-square" alt="PyTorch CUDA MPS CPU" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md"><img src="https://img.shields.io/badge/SpecTTS-1.93%C3%97_Self--Spec_%C3%97_PRM-0F766E?style=flat-square" alt="SpecTTS Layer-Skip Self-Speculative x PRM" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md"><img src="https://img.shields.io/badge/NSA_%C3%97_Sink--KIVI-18.2%C3%97_Decode_BW-0284C7?style=flat-square" alt="Native Sparse Attention x Sink-KIVI" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://img.shields.io/badge/Rec--Agent-1M_CSR_Trie_%2B_Sink--KIVI_%2B_GRPO-4F46E5?style=flat-square" alt="Generative Rec Agent" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-1E293B?style=flat-square" alt="MIT License" /></a>

In [Antares Lab](https://github.com/antares-ethan/antares-lab), I test how self-speculative decoding, test-time compute scaling, sparse attention, KV cache quantization, and visual token pruning affect inference speed and accuracy. The lab also covers RL post-training and million-scale generative recommendation.

The `v0.5` snapshot includes **207 verified tests**, bilingual architecture blueprints for [SpecTTS (Layer-Skip Self-Spec × PRM)](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md), [Native Sparse Attention](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md), and [Generative Rec-Agent](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md), zero-auxiliary-model Layer-Skip Self-Speculative Decoding (`1.93×` wall-clock decode speedup, `100%` greedy exact, analytical L1 `1.14e-07`), Neural PRM Weighted Majority (`45.3% → 85.8%`, `+12.6 pp` equal-latency gain), a 1M-SID CSR/Bitset Prefix-Trie (`25.69 MiB`, `49.6×` smaller than pointer Trie), and `rec_agent × Sink-KIVI` serving (`5.90×` decode speedup).

<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/spec_tts_frontier.png" alt="Antares Lab v0.5 SpecTTS Co-Design Frontier: Self-Distillation, Wall-Clock Speedup Surface, Neural PRM Test-Time Scaling, and End-to-End Accuracy vs Latency" width="100%" /></a><br />
<sub><strong>SpecTTS (v0.5: Layer-Skip Self-Spec × Neural PRM)</strong> — 1.93× real wall-clock decode speedup with 0 auxiliary model weights (100% bit-exact greedy, MC TV 0.0086, 2.45× layer-step savings after self-distillation), Neural PRM Weighted Majority scaling from 45.3% → 85.8% (+40.5 pp at 0.3 μs/traj), and +12.6 pp equal-latency gain.</sub>

<details>
  <summary><strong>More v0.5 experiment figures and metrics (NSA × Sink-KIVI, 1M CSR Trie × ETEGRec, Rec-Agent GRPO, DivMerge)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/sparse_attention_frontier.png" alt="Antares Lab Native Sparse Attention Scaling, NIAH Block-Boundary Retrieval and Joint NSA x Sink-KIVI Co-Design Frontier" width="100%" /></a><br />
        <sub><strong>Native Sparse Attention (NSA) × Sink-KIVI</strong> — 3.92× batched decode speedup at S=4096, 94.4% NIAH recall (+38.9 pp on boundary straddles vs Block Top-K), and 18.21× effective decode KV bandwidth reduction (up to 31.36× at 2-bit).</sub>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/rec_agent_scale_codesign.png" alt="Antares Lab v0.4 Rec-Agent Scale Co-Design: 1M CSR/Bitset Trie, Long-History Sink-KIVI Serving, and ETEGRec Alignment" width="100%" /></a><br />
        <sub><strong>Rec-Agent Scale Co-Design (v0.4)</strong> — 1M-SID CSR/Bitset Trie in 25.69 MiB (5.6 ms 50K OOS toggle), 5.90× decode speedup &amp; 3.08×–4.95× KV compression at S=2048 via Sink-KIVI, and ETEGRec alternating alignment (0.3497 NDCG@10, 100% compliance).</sub>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/rec_agent_ablation.png" alt="Antares Lab End-to-End Generative Recommendation Agent GRPO Curve and 5-System Ablation" width="100%" /></a><br />
        <sub><strong>Generative Rec-Agent (RQ-VAE + Trie + GRPO)</strong> — +75% NDCG@10 over SFT+Trie (0.496), 100% hard constraint compliance, and 81% cold-start recall at 20.2 ms median latency.</sub>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/kv_quant_codesign.png" alt="Antares Lab Sink-KIVI Asymmetric KV Quantization and DivMerge Co-Design Frontier" width="100%" /></a><br />
        <sub><strong>Sink-KIVI × DivMerge Co-Design</strong> — 12.56× KV compression and 3.04× prefill speedup at 0.9991 cosine (Pareto sweet spot), reaching up to 20.21× KV reduction (−95.1%).</sub>
      </td>
    </tr>
  </table>
  <p><sub>All numbers above reflect the documented <code>v0.5</code> experimental snapshot on <code>antares-lab</code>. Newer development commits on <code>main</code> may extend beyond this snapshot.</sub></p>
</details>

## More local-first tools and agent skills

MIT-licensed tools built around browser replays, shrunk counterexamples, and self-contained offline reports.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/whichbyte"><strong>WhichByte</strong></a> &nbsp; <a href="https://github.com/antares-ethan/whichbyte/releases/tag/v0.1.0"><sub>v0.1.0</sub></a><br />
      <a href="https://antares-ethan.github.io/whichbyte/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="WhichByte Live Demo" /></a><br />
      <sub>Find numeric fields in binary files by example. Test a new file, then export a Python or JavaScript reader.</sub><br /><br />
      <a href="https://antares-ethan.github.io/whichbyte/"><img src="https://raw.githubusercontent.com/antares-ethan/whichbyte/v0.1.0/assets/whichbyte.gif" alt="Two square PNGs match at two offsets. A rectangle reveals which offset reads width and which reads height." width="100%" /></a><br />
      <sub><a href="https://antares-ethan.github.io/whichbyte/">Which bytes store a PNG’s width? →</a></sub>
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

### Install into Codex or Claude Code

```sh
npx skills add antares-ethan/diffseed --skill diffseed
npx skills add antares-ethan/tweenprint --skill tweenprint
npx skills add antares-ethan/clickmend --skill clickmend
npx skills add antares-ethan/patchtidy --skill patchtidy
```

Find selected skills on [skills.sh](https://skills.sh/antares-ethan/diffseed) and [Agensi](https://www.agensi.io/creators/ethan-pu).

<details>
  <summary><strong>Try Pullplug locally in one command (no global install)</strong></summary>

```sh
npx --yes https://github.com/antares-ethan/pullplug/releases/download/v0.1.0/pullplug-0.1.0.tgz demo
```

</details>

## Other public projects

- [**FrameDrop**](https://framedrop.cc) — Multi-device Apple wallpaper editions, native macOS `.heic` dynamic wallpapers, [Lock Screen Safe-Zone Lab](https://framedrop.cc/check/), and [iOS Shortcuts](https://framedrop.cc/shortcuts/), alongside [**FrameDrop Studio**](https://studio.framedrop.cc) for automated device mockups and print packaging.

Follow updates on [X (@antares_ethan)](https://x.com/antares_ethan).

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="Evidence over heuristics · Deterministic local verification · Open MIT artifacts" src="./assets/footer-dark.svg" width="100%" />
</picture>
