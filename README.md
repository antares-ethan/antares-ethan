<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ethan Pu (Yuchun Pu) — Creator of Oltan · AI Systems Researcher focused on Coding Agent Reliability" src="./assets/banner-light.svg" width="100%" />
</picture>

**Ethan Pu (`Yuchun Pu`)** — **Creator of Oltan**, building local-first software *crafted for the AI era* (*with AI on board, you stay at the helm*).

I’m an AI systems researcher working on **coding agent reliability**, **efficient model inference**, and **robustness under distribution shift**. From peer-reviewed open-set anomaly detection and explainable deep learning to open-source verification harnesses, my work focuses on catching failures that look like success.

<sub><a href="#coding-agent-reliability">Coding Agent Reliability</a> · <a href="#selected-publications">Selected Publications</a> · <a href="#antares-lab">Antares Lab</a> · <a href="#more-local-first-tools">More Local-First Tools</a> · <a href="https://x.com/antares_ethan">X (@antares_ethan)</a></sub>

## Coding Agent Reliability

### When a coding agent fails, does the client notice?

In one [TurnDrill](https://github.com/antares-ethan/turndrill) replay, the agent’s final event says `failed`. An older version of `codex-acp` replies with `end_turn`, signaling success. The fixed version reports the error (`-32603`).

[**Compare the two responses →**](https://antares-ethan.github.io/turndrill/) (first row, `internalServerError`).

The demo runs six synthetic Codex app-server traces against a bundled sample client. With **Node.js 22+**, expect **6 PASS** lines. The replay needs no API key or model calls.

```sh
npx --yes turndrill@0.1.1 demo
```

[GitHub](https://github.com/antares-ethan/turndrill) · [npm 0.1.1](https://www.npmjs.com/package/turndrill) · [skills.sh](https://skills.sh/antares-ethan/turndrill) · [Release v0.1.1](https://github.com/antares-ethan/turndrill/releases/tag/v0.1.1) · [Matrix preview](https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/preview.png)

<a href="https://antares-ethan.github.io/turndrill/"><img src="https://raw.githubusercontent.com/antares-ethan/turndrill/main/docs/turn-check.gif" alt="A failed turn appears as completed in the faulty client. The healthy client reports failed, then completes the next turn." width="560" /></a><br />
<sub>Faulty and healthy sample clients checked against the same synthetic failed turn. The faulty client reports completion, while the healthy client reports the failure and completes the next turn.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Research map showing parallel tracks for Coding Agent Reliability (TurnDrill, DiffSeed, PatchTidy) and Model Experiments (Antares Lab)" src="./assets/architecture-light.svg" width="100%" />
</picture>

### Checking code changes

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
      <a href="https://antares-ethan.github.io/patchtidy/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="PatchTidy Live Demo" /></a>
      <a href="https://skills.sh/antares-ethan/patchtidy"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="PatchTidy on skills.sh" /></a><br />
      <sub>Two tests pass locally while one fails on the staged change. This Agent Skill checks the staged patch you intend to ship and verifies small fixes when asked.</sub><br /><br />
      <a href="https://antares-ethan.github.io/patchtidy/"><img src="https://raw.githubusercontent.com/antares-ethan/patchtidy/v0.1.0/docs/patchtidy.gif" alt="PatchTidy compares three snapshots. Only the staged change includes the end day." width="100%" /></a><br />
      <sub><a href="https://antares-ethan.github.io/patchtidy/">Find the extra day →</a> · <a href="https://github.com/antares-ethan/patchtidy/blob/v0.1.0/EXAMPLES.md">Worked examples</a></sub>
    </td>
  </tr>
</table>

### Merged upstream contributions

- [`stablyai/orca#68672`](https://github.com/stablyai/orca/pull/68672) — hardened terminal session resume detection across subshells, brace groups, shell negation, and `sudo` value flags.
- [`vercel-labs/skills#3109`](https://github.com/vercel-labs/skills/pull/3109) — prevented a GitHub visibility check from firing when users opt out of telemetry.

## Selected Publications

Peer-reviewed research published as **Yuchun Pu** on explainable deep learning, open-set anomaly detection, and representation learning under distribution shift.

<table>
  <tr>
    <td width="24%" valign="top">
      <img src="https://img.shields.io/badge/2025-1E293B?style=flat-square" alt="2025" /><br />
      <img src="https://img.shields.io/badge/npj_Climate_%26_Atmos._Sci.-0369A1?style=flat-square" alt="npj Climate and Atmospheric Science" /><br />
      <sub>Nature Portfolio</sub>
    </td>
    <td width="76%" valign="top">
      <strong>Toward long-range ENSO prediction with an explainable deep learning model</strong><br />
      <sub>Qi Chen, Yinghao Cui, Guobin Hong, Karumuri Ashok, <strong>Yuchun Pu</strong>, Xiaogu Zheng, Xuanze Zhang, Wei Zhong, Peng Zhan, Zhonglei Wang</sub><br />
      <sub><em>npj Climate and Atmospheric Science</em>, Vol. 8, Art. 259 (2025)</sub><br />
      <sub>Introduced CTEFNet (CNN + Transformer) for multivariate climate forecasting up to 20-month lead times, mitigating the spring predictability barrier with gradient-based physical precursor attribution.</sub><br />
      <sub><a href="https://doi.org/10.1038/s41612-025-01159-w">DOI</a> · <a href="https://arxiv.org/abs/2503.19502">arXiv:2503.19502</a></sub>
    </td>
  </tr>
  <tr>
    <td width="24%" valign="top">
      <img src="https://img.shields.io/badge/2022-1E293B?style=flat-square" alt="2022" /><br />
      <img src="https://img.shields.io/badge/ICES_J._Marine_Sci.-4F46E5?style=flat-square" alt="ICES Journal of Marine Science" /><br />
      <sub>Oxford Academic</sub>
    </td>
    <td width="76%" valign="top">
      <strong>Contrastive learning-based image retrieval for automatic recognition of <em>in situ</em> marine plankton images</strong><br />
      <sub>Zhenyu Yang, Jianping Li, Tao Chen, <strong>Yuchun Pu</strong>, Zhenghui Feng</sub><br />
      <sub><em>ICES Journal of Marine Science</em>, Vol. 79(10), pp. 2643–2655 (2022)</sub><br />
      <sub>Formulated <em>in situ</em> underwater recognition as supervised contrastive image retrieval (IsPlanktonIR), improving robustness to dataset shift, long-tailed imbalance, and open-set taxa.</sub><br />
      <sub><a href="https://doi.org/10.1093/icesjms/fsac198">DOI</a></sub>
    </td>
  </tr>
  <tr>
    <td width="24%" valign="top">
      <img src="https://img.shields.io/badge/2021-1E293B?style=flat-square" alt="2021" /><br />
      <img src="https://img.shields.io/badge/ICCVW-059669?style=flat-square" alt="IEEE/CVF ICCV Workshops" />
      <img src="https://img.shields.io/badge/First_Author-D97706?style=flat-square" alt="First Author" /><br />
      <sub>IEEE/CVF Workshop</sub>
    </td>
    <td width="76%" valign="top">
      <strong>Anomaly Detection for In situ Marine Plankton Images</strong><br />
      <sub><strong>Yuchun Pu</strong>, Zhenghui Feng, Zhonglei Wang, Zhenyu Yang, Jianping Li</sub><br />
      <sub><em>Proc. IEEE/CVF International Conference on Computer Vision Workshops (ICCVW)</em>, pp. 3654–3664 (2021)</sub><br />
      <sub>Proposed a two-stage open-set anomaly detection pipeline and specialized pre-training loss to separate unseen anomalies while preserving normal-class recognition accuracy.</sub><br />
      <sub><a href="https://doi.org/10.1109/ICCVW54120.2021.00409">DOI</a> · <a href="https://openaccess.thecvf.com/content/ICCV2021W/CVIO/html/Pu_Anomaly_Detection_for_In_Situ_Marine_Plankton_Images_ICCV_2021_paper.html">CVF Open Access</a></sub>
    </td>
  </tr>
</table>

## Antares Lab

<a href="https://github.com/antares-ethan/antares-lab"><strong>Antares Lab</strong></a> (<code>v0.7</code> snapshot) &nbsp;
<a href="https://github.com/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/PyTorch-CUDA_%7C_MPS_%7C_CPU-2563EB?style=flat-square" alt="PyTorch CUDA MPS CPU" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/hw-sw-kernel-codesign.md"><img src="https://img.shields.io/badge/HW%2FSW_Kernels-128%C3%97_Scratch_%7C_Triton_%2B_Arbor-DC2626?style=flat-square" alt="AI-Driven HW/SW Kernel Co-Design and Triton Synthesis" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/dynamic-progressive-vlm-pruning.md"><img src="https://img.shields.io/badge/Dynamic_VLM-6.2%C3%97--11.2%C3%97_KV_%7C_1.83%C3%97_TTFT-4F46E5?style=flat-square" alt="Dynamic Multi-Slice & Cross-Layer Progressive VLM Pruning" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md"><img src="https://img.shields.io/badge/SpecTTS-1.93%C3%97_Self--Spec_%C3%97_PRM-0F766E?style=flat-square" alt="SpecTTS Layer-Skip Self-Speculative x PRM" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md"><img src="https://img.shields.io/badge/NSA_%C3%97_Sink--KIVI-18.2%C3%97_Decode_BW-0284C7?style=flat-square" alt="Native Sparse Attention x Sink-KIVI" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md"><img src="https://img.shields.io/badge/Rec--Agent-1M_CSR_Trie_%2B_Sink--KIVI_%2B_GRPO-6366F1?style=flat-square" alt="Generative Rec Agent" /></a>
<a href="https://skills.sh/antares-ethan/antares-lab"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="Antares Lab on skills.sh" /></a>
<a href="https://github.com/antares-ethan/antares-lab/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-1E293B?style=flat-square" alt="MIT License" /></a>

In [Antares Lab](https://github.com/antares-ethan/antares-lab), I test how fused kernel synthesis, dynamic visual token pruning, self-speculative decoding, test-time compute scaling, sparse attention, and KV cache quantization affect inference speed and accuracy. The lab also covers RL post-training and million-scale generative recommendation.

The `v0.7` snapshot includes **280 verified tests**, bilingual architecture blueprints for [AI-Driven HW/SW Kernel Co-Design](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/hw-sw-kernel-codesign.md), [Dynamic Multi-Slice & Progressive VLM Pruning](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/dynamic-progressive-vlm-pruning.md), [SpecTTS (Layer-Skip Self-Spec × PRM)](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md), [Native Sparse Attention](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/native-sparse-attention.md), and [Generative Rec-Agent](https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/generative-rec-agent.md), zero-materialization `Sink-KIVI` fused decode kernels (`128.0×` scratchpad cut, `29/29` differential equivalence PASS & `4/4` adversarial reward-hacking rejection, Triton AST linter + Arbor UCB1 search up to `30.76×` H100 / `15.20×` B200 16K roofline), entropy-aware multi-image VLM pruning (`+35.9 pp` FG recall, `6.16×–11.18×` KV compression), Layer-Skip Self-Speculative Decoding (`1.93×` decode speedup, PRM `45.3% → 85.8%`), and a 1M-SID CSR/Bitset Prefix-Trie (`25.69 MiB`) with `rec_agent × Sink-KIVI` serving (`5.90×` decode speedup).

<a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/hw-sw-kernel-codesign.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/kernel_codesign_frontier.png" alt="Antares Lab v0.7 AI-Driven HW/SW Co-Design: Zero-Materialization Scratchpad, H100/B200 Roofline Scaling, Arbor UCB1 Search, and Differential Equivalence Gate" width="100%" /></a><br />
<sub><strong>AI-Driven HW/SW Kernel Co-Design (v0.7)</strong> — Zero-materialization Sink-KIVI decode (128× scratchpad cut, 1.49e-07 worst error, 100% Top-1), Triton AST/SRAM linter + 29/29 differential equivalence &amp; 4/4 reward-hacking fault rejection, and verifier-gated Arbor UCB1 search (28.45×–30.76× H100 / 14.89×–15.20× B200 16K roofline, 11/11 masked loads).</sub>

<details>
  <summary><strong>More v0.7 experiment figures and metrics (Dynamic VLM Pruning, SpecTTS, NSA × Sink-KIVI, 1M CSR Trie × ETEGRec)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/dynamic-progressive-vlm-pruning.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/dynamic_progressive_vlm_frontier.png" alt="Antares Lab v0.6 Dynamic Multi-Slice Budgeting & Cross-Layer Progressive VLM Pruning Frontier" width="100%" /></a><br />
        <sub><strong>Dynamic Multi-Slice &amp; Progressive VLM Pruning (v0.6)</strong> — 4D entropy-aware water-filling (+35.9 pp FG recall, 100% recall at 50%), Hybrid Dynamic + Pyramid prefill (1.48×–1.83× TTFT speedup, 90.3% FG recall vs. 1.7% FastV collapse), and Progressive × Sink-KIVI KV compression (6.16×–7.54× 4-bit, 0.9987 cos; 11.18× 2-bit).</sub>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/antares-lab/blob/main/docs/architecture/self-speculative-tts.md"><img src="https://raw.githubusercontent.com/antares-ethan/antares-lab/main/docs/spec_tts_frontier.png" alt="Antares Lab v0.5 SpecTTS Co-Design Frontier: Self-Distillation, Wall-Clock Speedup Surface, Neural PRM Test-Time Scaling, and End-to-End Accuracy vs Latency" width="100%" /></a><br />
        <sub><strong>SpecTTS (v0.5: Layer-Skip Self-Spec × Neural PRM)</strong> — 1.93× real wall-clock decode speedup with 0 auxiliary weights (100% greedy exact, MC TV 0.0086, 2.45× layer-step savings), Neural PRM Weighted Majority scaling 45.3% → 85.8% (+40.5 pp at 0.3 μs/traj), and +12.6 pp equal-latency gain.</sub>
      </td>
    </tr>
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
  </table>
  <p><sub>All numbers above reflect the documented <code>v0.7</code> experimental snapshot on <code>antares-lab</code>. Newer development commits on <code>main</code> may extend beyond this snapshot.</sub></p>
</details>

## More Local-First Tools

MIT-licensed tools and Agent Skills built around browser replays, shrunk counterexamples, and self-contained offline reports.

| Tool | Stack | What it does | Links |
| :--- | :--- | :--- | :--- |
| [**WhichByte**](https://github.com/antares-ethan/whichbyte) <sub>`v0.1.0`</sub> | Binary / Reverse | Find numeric fields in binary files by example, test new files, and export a Python or JS reader. | [Demo](https://antares-ethan.github.io/whichbyte/) |
| [**TweenPrint**](https://github.com/antares-ethan/tweenprint) | Python · CV · CSS | Measure UI motion from a local screen recording and reconstruct editable CSS keyframes side by side. | [Demo](https://antares-ethan.github.io/tweenprint/) · [skills.sh](https://skills.sh/antares-ethan/tweenprint) · [Agensi](https://www.agensi.io/creators/ethan-pu) |
| [**ClickMend**](https://github.com/antares-ethan/clickmend) | Python · VLM | Ground a stale tutorial step against your current screenshot to locate moved controls or access gates. | [Demo](https://antares-ethan.github.io/clickmend/) · [skills.sh](https://skills.sh/antares-ethan/clickmend) · [Agensi](https://www.agensi.io/skills/clickmend-fix-outdated-tutorials-with-screenshots) |
| [**Pullplug**](https://github.com/antares-ethan/pullplug) | TS · Playwright | Cut off one external origin at a time in local Chromium and inspect visual and interactive regressions. | [Demo](https://antares-ethan.github.io/pullplug/) · [skills.sh](https://skills.sh/antares-ethan/pullplug) · [Release](https://github.com/antares-ethan/pullplug/releases/tag/v0.1.0) |

<details>
  <summary><strong>Animated demos &amp; one-line installs (WhichByte, TweenPrint, ClickMend, Pullplug, Codex / Claude Code skills)</strong></summary>
  <br />
  <table>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/whichbyte"><strong>WhichByte</strong></a> &nbsp; <a href="https://github.com/antares-ethan/whichbyte/releases/tag/v0.1.0"><sub>v0.1.0</sub></a><br />
        <a href="https://antares-ethan.github.io/whichbyte/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="WhichByte Live Demo" /></a><br />
        <a href="https://antares-ethan.github.io/whichbyte/"><img src="https://raw.githubusercontent.com/antares-ethan/whichbyte/v0.1.0/assets/whichbyte.gif" alt="Two square PNGs match at two offsets. A rectangle reveals which offset reads width and which reads height." width="100%" /></a><br />
        <sub><a href="https://antares-ethan.github.io/whichbyte/">Which bytes store a PNG’s width? →</a></sub>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/tweenprint"><strong>TweenPrint</strong></a><br />
        <a href="https://antares-ethan.github.io/tweenprint/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="TweenPrint Live Demo" /></a>
        <a href="https://skills.sh/antares-ethan/tweenprint"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="TweenPrint on skills.sh" /></a><br />
        <a href="https://antares-ethan.github.io/tweenprint/"><img src="https://raw.githubusercontent.com/antares-ethan/tweenprint/main/docs/demo-en.gif" alt="TweenPrint motion reconstruction demo" width="100%" /></a>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/clickmend"><strong>ClickMend</strong></a><br />
        <a href="https://antares-ethan.github.io/clickmend/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="ClickMend Live Demo" /></a>
        <a href="https://skills.sh/antares-ethan/clickmend"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="ClickMend on skills.sh" /></a><br />
        <a href="https://antares-ethan.github.io/clickmend/"><img src="https://raw.githubusercontent.com/antares-ethan/clickmend/main/docs/clickmend-en.gif" alt="ClickMend multimodal tutorial grounding demo" width="100%" /></a>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/antares-ethan/pullplug"><strong>Pullplug</strong></a><br />
        <a href="https://antares-ethan.github.io/pullplug/"><img src="https://img.shields.io/badge/Live_Demo-0284C7?style=flat-square" alt="Pullplug Live Demo" /></a>
        <a href="https://skills.sh/antares-ethan/pullplug"><img src="https://img.shields.io/badge/skills.sh-4F46E5?style=flat-square" alt="Pullplug on skills.sh" /></a>
        <img src="https://img.shields.io/badge/Zero_Cloud_CLI-334155?style=flat-square" alt="Zero Cloud CLI" /><br />
        <a href="https://antares-ethan.github.io/pullplug/"><img src="https://raw.githubusercontent.com/antares-ethan/pullplug/main/docs/demo.gif" alt="Pullplug dependency fault-injection demo" width="100%" /></a>
      </td>
    </tr>
  </table>

  <h3>Install into Codex or Claude Code</h3>

  <pre><code>npx skills add antares-ethan/turndrill --skill turndrill
npx skills add antares-ethan/diffseed --skill diffseed
npx skills add antares-ethan/tweenprint --skill tweenprint
npx skills add antares-ethan/clickmend --skill clickmend
npx skills add antares-ethan/patchtidy --skill patchtidy
npx skills add antares-ethan/pullplug --skill pullplug
npx skills add antares-ethan/antares-lab --skill antares-lab</code></pre>

  <h3>Try Pullplug locally (no global install)</h3>

  <pre><code>npx --yes https://github.com/antares-ethan/pullplug/releases/download/v0.1.0/pullplug-0.1.0.tgz demo</code></pre>
</details>

### Other public projects

<sub><a href="https://framedrop.cc">FrameDrop</a> — Curated wallpaper editions, browser-local macOS <code>.heic</code> dynamic wallpapers, and <a href="https://studio.framedrop.cc">FrameDrop Studio</a>.</sub>

Follow updates on [X (@antares_ethan)](https://x.com/antares_ethan).

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="Evidence over heuristics · Deterministic local verification · Open MIT artifacts" src="./assets/footer-dark.svg" width="100%" />
</picture>
