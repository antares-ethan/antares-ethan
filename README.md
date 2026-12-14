<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ethan Pu — AI Researcher in LLM & Multimodal Algorithms" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/Research-LLM_%26_Multimodal_Algorithms-0F172A?style=flat-square&labelColor=0284C7" alt="Research: LLM & Multimodal Algorithms" />
  <img src="https://img.shields.io/badge/Topics-VLM_%C2%B7_Reasoning_%C2%B7_Agentic_Systems-0F172A?style=flat-square&labelColor=4F46E5" alt="Topics" />
  <img src="https://img.shields.io/badge/Stack-Python_%C2%B7_TypeScript_%C2%B7_Swift_6-0F172A?style=flat-square&labelColor=334155" alt="Stack" />
  <a href="https://framedrop.cc"><img src="https://img.shields.io/badge/Studio-FrameDrop-0F172A?style=flat-square&labelColor=D97706" alt="FrameDrop" /></a>
  <a href="https://x.com/antares_ethan"><img src="https://img.shields.io/badge/X-@antares__ethan-0F172A?style=flat-square&labelColor=111827&logo=x&logoColor=white" alt="X @antares_ethan" /></a>
</p>

> **AI Researcher specializing in Large Language Models (LLMs) and Multimodal Algorithms**, with years of research and engineering across language reasoning, vision-language understanding, and generative modeling.  
> Here I release **local-first open-source artifacts & Agent Skills** that pair foundation models with deterministic visual grounding, differential verification, and inspectable workflows.

---

### Research Focus

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Large Language Models &amp; Agentic Reasoning</strong><br />
      Structured reasoning, tool-use reliability, and composable <code>SKILL.md</code> harnesses that turn coding models into repeatable, low-hallucination engineering loops.
    </td>
    <td width="50%" valign="top">
      <strong>Multimodal Algorithms &amp; Visual Grounding</strong><br />
      Vision-language understanding paired with classical computer vision, pixel-level UI diffing, and motion trajectory estimation from real screen captures.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Automated Verification &amp; Differential Eval</strong><br />
      Counterexample synthesis, input shrinking, and dependency fault-injection harnesses for auditing LLM-authored code changes and frontend resilience.
    </td>
    <td width="50%" valign="top">
      <strong>Generative Visual Systems &amp; Human–AI Craft</strong><br />
      High-resolution aesthetic generation pipelines for Apple displays alongside low-latency native Swift 6 macOS AI workbenches.
    </td>
  </tr>
</table>

---

### Selected Open-Source Artifacts

MIT-licensed, zero-extra-API-key tools built around **reproducible visual evidence** — side-by-side replays, shrunk witnesses, and self-contained interactive reports.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/diffseed"><strong>DiffSeed</strong></a> &nbsp;<code>Python</code> <code>JS/TS</code> · <a href="https://antares-ethan.github.io/diffseed/"><strong>Live Demo</strong></a> · <a href="https://skills.sh/antares-ethan/diffseed"><code>skills.sh</code></a><br />
      <sub>Compare a function before and after an LLM refactor, shrink a reproducible counterexample, and export a standalone regression test.</sub><br /><br />
      <a href="https://github.com/antares-ethan/diffseed"><img src="https://raw.githubusercontent.com/antares-ethan/diffseed/main/docs/demo-en.gif" alt="DiffSeed counterexample shrinking demo" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/tweenprint"><strong>TweenPrint</strong></a> &nbsp;<code>Python</code> <code>CV</code> <code>CSS</code> · <a href="https://antares-ethan.github.io/tweenprint/"><strong>Live Demo</strong></a> · <a href="https://skills.sh/antares-ethan/tweenprint"><code>skills.sh</code></a><br />
      <sub>Measure UI motion from a local screen recording and reconstruct editable CSS keyframes with a scrubbable side-by-side replay.</sub><br /><br />
      <a href="https://github.com/antares-ethan/tweenprint"><img src="https://raw.githubusercontent.com/antares-ethan/tweenprint/main/docs/demo-en.gif" alt="TweenPrint motion reconstruction demo" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/clickmend"><strong>ClickMend</strong></a> &nbsp;<code>Python</code> <code>VLM</code> · <a href="https://antares-ethan.github.io/clickmend/"><strong>Live Demo</strong></a> · <a href="https://skills.sh/antares-ethan/clickmend"><code>skills.sh</code></a><br />
      <sub>Ground a stale tutorial step against your current screenshot to pinpoint the moved control, explain access gates, or ask for the missing view.</sub><br /><br />
      <a href="https://github.com/antares-ethan/clickmend"><img src="https://raw.githubusercontent.com/antares-ethan/clickmend/main/docs/clickmend-en.gif" alt="ClickMend multimodal tutorial grounding demo" width="100%" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/antares-ethan/pullplug"><strong>Pullplug</strong></a> &nbsp;<code>TypeScript</code> <code>Playwright</code> · <a href="https://antares-ethan.github.io/pullplug/"><strong>Live Demo</strong></a><br />
      <sub>Cut off one external origin at a time in local Chromium and inspect visual and interactive regressions side by side.</sub><br /><br />
      <a href="https://github.com/antares-ethan/pullplug"><img src="https://raw.githubusercontent.com/antares-ethan/pullplug/main/docs/demo.gif" alt="Pullplug dependency fault-injection demo" width="100%" /></a>
    </td>
  </tr>
</table>

**Install directly into Codex or Claude Code:**

```sh
npx skills add antares-ethan/diffseed --skill diffseed
npx skills add antares-ethan/tweenprint --skill tweenprint
npx skills add antares-ethan/clickmend --skill clickmend
```

---

### Applied Generative Products & Prototypes

| System | Domain | Overview |
| :--- | :--- | :--- |
| **[FrameDrop](https://framedrop.cc)** | Generative Visual Systems | 64+ multi-device 5K/6K Apple wallpaper editions across 17 collections — with native macOS `.heic` Day & Night dynamic wallpapers, an in-browser [Lock Screen Safe-Zone Lab](https://framedrop.cc/check/), and [iOS Shortcuts](https://framedrop.cc/shortcuts/) daily rotation. |
| **[FrameDrop Studio](https://studio.framedrop.cc)** | Creative Automation | Automated device mockup pipeline and lossless 5-ratio print packager for designers and indie makers. |
| **Native macOS AI Workbench** *(in research)* | Human–AI Systems | Local-first launcher, OCR clipboard, and multi-agent coding supervision surface written in Swift 6. |

---

<p align="center">
  <sub><em>LLM reasoning · Multimodal grounding · Deterministic local verification</em></sub>
</p>
