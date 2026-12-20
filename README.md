<img src="https://raw.githubusercontent.com/wmwallace/wmwallace/main/banner.svg" alt="William Wallace, Public Health, Strategy and Technology. I help public agencies use data and community input to set priorities and put decisions into practice." width="100%" />

<br />

[**williamlwallace.com**](https://williamlwallace.com) &nbsp;·&nbsp; [**usekelvin.app**](https://www.usekelvin.app) &nbsp;·&nbsp; [**trendytechtribe.com**](https://trendytechtribe.com) &nbsp;·&nbsp; [contact@williamlwallace.com](mailto:contact@williamlwallace.com)

---

## About

My training is in public health (MPH, University of Washington), and I have spent nearly seven years in public health and state government.

At Washington State Parks I lead strategy and analysis for four statewide programs. I give leadership the analysis it needs to make a decision, then help turn that decision into a plan. Before that, I was a shift lead at the CDC's Seattle Quarantine Station through the COVID-19 response.

Outside of work, I build software. I taught myself, and the projects below are where I learn.

---

## Projects

### [Kelvin](https://github.com/wmwallace/Kelvin) &nbsp; [![release](https://img.shields.io/github/v/release/wmwallace/Kelvin?style=flat-square&label=release&color=00f0ff&labelColor=09090b)](https://github.com/wmwallace/Kelvin/releases) &nbsp; <sub>open source · pre-alpha · <a href="https://www.usekelvin.app">usekelvin.app</a></sub>

A free, open-source photo editor for Mac, with an iPhone app in progress. It reads each photo on your own device and suggests three or four finished edits to choose from. No cloud, no account, nothing uploaded. This is my first open-source project, and I designed and built it on my own.

One decision I'm glad I tested: I tried a large AI model against a simpler tool Apple already provides. The simpler tool gave better results and was far faster, so I dropped the model.

<details>
<summary><b>Technical details</b></summary>

<br />

| | |
|---|---|
| **Pipeline** | Decode once per file, keep everything interactive on a proxy, go full-resolution only on export — a 45 MP RAW stays responsive |
| **Candidates** | Four options render as parameter swaps against a texture already on the GPU, so generating them is nearly free |
| **Performance** | Brush-stroke rendering cut from 17.3 ms to 0.8 ms per frame |
| **Division of labour** | The scene reader makes categorical judgments only. Every number comes from a deterministic, unit-tested engine that can be benchmarked against baselines |
| **Measured, not guessed** | Every engine change is scored on two corpora of real edits. That is how a bundled 2B vision-language model was retired for Apple's Vision framework in 0.9: better on both corpora, 5 s → 0.1 s per photo, a 1.5 GB download → 5 MB |
| **Testing** | 1,100+ tests, with CI on every pull request |

<sub>Swift · SwiftUI · Core Image · Vision · Metal · XCTest</sub>

<sub>Swift · SwiftUI · Core Image · Vision · Metal · XCTest</sub>

</details>

### [Trendy Tech Tribe](https://trendytechtribe.com)

A technology publication covering AI, semiconductors, EVs, energy, and markets. I designed, built, and run it on my own. Every article is checked against its sources before it publishes.

<details>
<summary><b>Technical details</b></summary>

<br />

| | |
|---|---|
| **Architecture** | Static and serverless on Astro, Vercel, and PostgreSQL with a self-hosted search index, chosen to run at near-zero fixed cost |
| **Editorial** | Every article clears verification before it publishes, and published work is re-checked as its sources change |
| **Scale** | 8 languages, full-text search, PWA, multi-channel distribution |
| **Reach** | Structured data, news sitemaps, and search-console analysis driving discovery |
| **Monetization** | Live display and affiliate placements, with consent management, ads.txt ownership, and disclosure compliance |

</details>

### [williamlwallace.com](https://williamlwallace.com)

My portfolio and résumé.

### [Claude Usage Tracker](https://github.com/hamed-elfayome/Claude-Usage-Tracker) &nbsp; [![stars](https://img.shields.io/github/stars/hamed-elfayome/Claude-Usage-Tracker?style=flat-square&label=stars&color=00f0ff&labelColor=09090b)](https://github.com/hamed-elfayome/Claude-Usage-Tracker)

A Mac menu bar app with more than 3,800 stars. I learned the Swift language to contribute to it. I found and fixed a crash, and five more of my contributions were accepted.

> Popover layout-recursion crash on macOS 26/27 (PR #265): native popover animation fed an unbounded layout loop; replaced with a SwiftUI entrance animation + click-race debounce. Thanks **@Leewallace017**
>
> <sub>Upstream <a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/releases/tag/v3.2.0">v3.2.0</a> release notes</sub>

<details>
<summary><b>How the crash was found</b></summary>

<br />

Clicking the menu bar icon crashed the app with `EXC_BAD_ACCESS` on macOS 26/27. The main thread was overflowing its stack in an AppKit and SwiftUI layout loop that never converged:

```
NSPopover.show
  └─ NSHostingView.windowDidLayout
       └─ updateAnimatedWindowSize
            └─ _NSPopoverWindow.setFrame:display:
                 └─ layout   (repeats ~6,500x)  →  stack overflow
```

The popover's hosting controller used `sizingOptions = .preferredContentSize`, added earlier to fix positioning, which continuously re-pushed the SwiftUI content size into the window. Paired with `NSPopover.animates = true`, the newer SwiftUI never settled the animated resize.

The fix disables the native popover animation so the resize cannot feed the loop, leaves the earlier sizing work intact, and replaces the motion with a SwiftUI fade and scale entrance that runs purely as a transform on a fixed-size view. A dismiss and re-open race in the click handler got a debounce on the way through.

</details>

<details>
<summary><b>Keep Awake</b> &nbsp;·&nbsp; merged (<a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/pull/282">#282</a>)</summary>

<br />

Sleep prevention so long agent runs do not die when the Mac idles. Built on a single named IOKit power assertion with one idempotent `reconcile()` owning create and release, so the kernel drops it automatically if the app exits.

- Auto mode driven by real session activity, with a configurable wind-down
- Injectable clock and assertion seams, so the state machine is testable without waiting on real time
- 29 unit tests: timer expiry, wind-down, crashed-session sweep, persistence round-trips
- 38 localization keys across all 13 supported languages

</details>

<sub>Also merged: session-naming fixes for the notch UI (<a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/pull/284">#284</a>), immediate menu bar recoloring when the tint changes (<a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/pull/315">#315</a>), a command-hook install fix (<a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/pull/343">#343</a>), and a single-instance guard on launch (<a href="https://github.com/hamed-elfayome/Claude-Usage-Tracker/pull/344">#344</a>).</sub>

---

<details>
<summary><b>Tools and languages</b></summary>

<br />

| | |
|---|---|
| **Languages** | TypeScript · JavaScript · Swift · Python · SQL |
| **Frontend** | React · Next.js · Astro · SwiftUI · Tailwind CSS |
| **Backend** | Node.js · Serverless · PostgreSQL · Redis · Vercel |
| **Native** | Swift · SwiftUI · AppKit · IOKit · Core Image · Metal · XCTest |
| **On-device AI** | MLX · Vision-language models · Local inference · Evaluation harnesses |
| **Business systems** | Power Automate · ArcGIS Online & Survey123 · SurveyMonkey · Requirements and vendor evaluation |
| **Data** | GIS and spatial analysis · Data visualization · Analytics |
| **Practice** | System design · Performance and cost optimization · Technical SEO · Security hardening |

</details>

<details>
<summary><sub>A note on this profile</sub></summary>

<br />

Much of what I build lives in private repositories, so the contribution graph here undersells the volume. The public proof is above: Kelvin's repository, the pull requests shipped upstream, and the sites themselves, which are live and running the work described.

</details>
