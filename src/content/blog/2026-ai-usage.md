---
title: "How I used AI in 2026"
description: "A privacy-safe look at the models, harnesses, sessions, and personal projects behind my AI-assisted year."
date: 2026-12-30
tags:
  - ai
  - coding
  - year-end
  - self-hosting
category: Engineering
draft: false
---

I wanted to look back at the year and see not just what I built, but which tools and models did the work. I went through the session logs on my pop-os laptop and Mac mini.

The short version: in the surviving logs, AI became a regular part of how I work, and the mix changed a lot. Pi and local models did a lot of the heavy lifting early on. Claude Code took over chunks of the coding. Hermes became the default toward the end of the year.

## The logs are incomplete

Claude's prompt index contains **422 privacy-safe session IDs** across 2026. Only **27** of those have a surviving main transcript; **395** indexed sessions have no transcript. There are also **2 transcript-only sessions** not present in the prompt index.

So the session and token numbers below are a **surviving-transcript sample**, not a complete-year measurement. I found a second issue too: Claude writes partial usage values while a response is streaming. I now use the final usage snapshot for each message instead of the first one.

| Month | Indexed Claude sessions | Prompt events |
|---|---:|---:|
| 01 | 8 | 58 |
| 02 | 35 | 181 |
| 03 | 38 | 101 |
| 04 | 49 | 282 |
| 05 | 139 | 1111 |
| 06 | 22 | 189 |
| 07 | 31 | 513 |
| 08 | 32 | 980 |
| 09 | 23 | 308 |
| 10 | 20 | 468 |
| 11 | 16 | 350 |
| 12 | 9 | 95 |

The prompt-index counts are in the [Claude prompt-index CSV](/data/2026-claude-prompt-index.csv). They show sessions, not tokens; the missing transcripts cannot be reconstructed from that index.

## The surviving-transcript sample

In the surviving transcripts, I found **649 session records**, including **270 subagent sessions**. That sample contains **64,504 recorded model responses or API calls** and **48.5M of recorded output tokens**. These are lower bounds, not full-year totals.

| Harness | Main sessions | Subagent sessions | Usage events | Output tokens |
|---|---:|---:|---:|---:|
| Claude Code | 29 | 0 | 18,820 | 13.1M |
| Pi | 116 | 250 | 36,567 | 25.3M |
| Hermes | 234 | 20 | 9,117 | 10.1M |
| **Total** | **379** | **270** | **64,504** | **48.5M** |

Most of the Pi and Claude Code history is on pop-os. Most of the Hermes history is on the Mac mini. The pop-os Hermes database only contains two December sessions, so I would not read that as a full year of Hermes usage on that machine.

<svg viewBox="0 0 780 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Main sessions in surviving transcripts" style="width:100%;height:auto;font-family:inherit">
<title>Main sessions in surviving transcripts</title><desc>August–December 2026 · incomplete coverage · subagent sessions excluded</desc>
<style>.ct{fill:var(--text,#24292f);font-size:12px}.cm{fill:var(--text-muted,#59636e);font-size:11px}.cg{stroke:var(--border,#d0d7de);stroke-width:1}.cb{fill:var(--surface,#fff)}.ctitle{fill:var(--text,#24292f);font-size:16px;font-weight:600}</style>
<text x="20" y="25" class="ctitle">Main sessions in surviving transcripts</text>
<text x="20" y="45" class="cm">August–December 2026 · incomplete coverage · subagent sessions excluded</text>
<line x1="58" y1="238.0" x2="758" y2="238.0" class="cg"/>
<text x="49" y="242.0" text-anchor="end" class="cm">0</text>
<line x1="58" y1="204.0" x2="758" y2="204.0" class="cg"/>
<text x="49" y="208.0" text-anchor="end" class="cm">40</text>
<line x1="58" y1="170.0" x2="758" y2="170.0" class="cg"/>
<text x="49" y="174.0" text-anchor="end" class="cm">80</text>
<line x1="58" y1="136.0" x2="758" y2="136.0" class="cg"/>
<text x="49" y="140.0" text-anchor="end" class="cm">120</text>
<line x1="58" y1="102.0" x2="758" y2="102.0" class="cg"/>
<text x="49" y="106.0" text-anchor="end" class="cm">160</text>
<line x1="58" y1="68.0" x2="758" y2="68.0" class="cg"/>
<text x="49" y="72.0" text-anchor="end" class="cm">200</text>
<text x="18" y="58" class="cm">sessions</text>
<rect x="92.0" y="234.6" width="72.0" height="3.4" fill="#c65d21" rx="2"><title>Claude Code: 4.00 sessions</title></rect>
<rect x="92.0" y="207.4" width="72.0" height="27.2" fill="#2a7f7f" rx="2"><title>Pi: 32.00 sessions</title></rect>
<rect x="92.0" y="204.8" width="72.0" height="2.5" fill="#6b5ca5" rx="2"><title>Hermes: 3.00 sessions</title></rect>
<text x="128.0" y="197.8" text-anchor="middle" class="ct">39</text>
<text x="128.0" y="258" text-anchor="middle" class="ct">Aug</text>
<rect x="232.0" y="235.4" width="72.0" height="2.5" fill="#c65d21" rx="2"><title>Claude Code: 3.00 sessions</title></rect>
<rect x="232.0" y="209.9" width="72.0" height="25.5" fill="#2a7f7f" rx="2"><title>Pi: 30.00 sessions</title></rect>
<rect x="232.0" y="199.8" width="72.0" height="10.2" fill="#6b5ca5" rx="2"><title>Hermes: 12.00 sessions</title></rect>
<text x="268.0" y="192.8" text-anchor="middle" class="ct">45</text>
<text x="268.0" y="258" text-anchor="middle" class="ct">Sep</text>
<rect x="372.0" y="234.6" width="72.0" height="3.4" fill="#c65d21" rx="2"><title>Claude Code: 4.00 sessions</title></rect>
<rect x="372.0" y="218.4" width="72.0" height="16.1" fill="#2a7f7f" rx="2"><title>Pi: 19.00 sessions</title></rect>
<rect x="372.0" y="204.0" width="72.0" height="14.4" fill="#6b5ca5" rx="2"><title>Hermes: 17.00 sessions</title></rect>
<text x="408.0" y="197.0" text-anchor="middle" class="ct">40</text>
<text x="408.0" y="258" text-anchor="middle" class="ct">Oct</text>
<rect x="512.0" y="231.2" width="72.0" height="6.8" fill="#c65d21" rx="2"><title>Claude Code: 8.00 sessions</title></rect>
<rect x="512.0" y="226.1" width="72.0" height="5.1" fill="#2a7f7f" rx="2"><title>Pi: 6.00 sessions</title></rect>
<rect x="512.0" y="187.0" width="72.0" height="39.1" fill="#6b5ca5" rx="2"><title>Hermes: 46.00 sessions</title></rect>
<text x="548.0" y="180.0" text-anchor="middle" class="ct">60</text>
<text x="548.0" y="258" text-anchor="middle" class="ct">Nov</text>
<rect x="652.0" y="229.5" width="72.0" height="8.5" fill="#c65d21" rx="2"><title>Claude Code: 10.00 sessions</title></rect>
<rect x="652.0" y="204.8" width="72.0" height="24.6" fill="#2a7f7f" rx="2"><title>Pi: 29.00 sessions</title></rect>
<rect x="652.0" y="72.2" width="72.0" height="132.6" fill="#6b5ca5" rx="2"><title>Hermes: 156.00 sessions</title></rect>
<text x="688.0" y="65.2" text-anchor="middle" class="ct">195</text>
<text x="688.0" y="258" text-anchor="middle" class="ct">Dec</text>
<rect x="35" y="282" width="12" height="12" fill="#c65d21" rx="2"/>
<text x="53" y="292" class="cm">Claude Code</text>
<rect x="280" y="282" width="12" height="12" fill="#2a7f7f" rx="2"/>
<text x="298" y="292" class="cm">Pi</text>
<rect x="525" y="282" width="12" height="12" fill="#6b5ca5" rx="2"/>
<text x="543" y="292" class="cm">Hermes</text>
</svg>

| Month | Claude Code | Pi | Hermes |
|---|---:|---:|---:|
| 08 | 4 | 32 | 3 |
| 09 | 3 | 30 | 12 |
| 10 | 4 | 19 | 17 |
| 11 | 8 | 6 | 46 |
| 12 | 10 | 29 | 156 |

## How the models changed

The model graph uses recorded **output tokens** from the surviving transcripts. I left out input and cache tokens so the chart stays readable and does not confuse cached context with new work. It should not be read as a complete-year model ranking.

<svg viewBox="0 0 780 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Recorded output tokens in surviving transcripts" style="width:100%;height:auto;font-family:inherit">
<title>Recorded output tokens in surviving transcripts</title><desc>Millions of output tokens · incomplete coverage · input and cache tokens excluded</desc>
<style>.ct{fill:var(--text,#24292f);font-size:12px}.cm{fill:var(--text-muted,#59636e);font-size:11px}.cg{stroke:var(--border,#d0d7de);stroke-width:1}.cb{fill:var(--surface,#fff)}.ctitle{fill:var(--text,#24292f);font-size:16px;font-weight:600}</style>
<text x="20" y="25" class="ctitle">Recorded output tokens in surviving transcripts</text>
<text x="20" y="45" class="cm">Millions of output tokens · incomplete coverage · input and cache tokens excluded</text>
<line x1="58" y1="238.0" x2="758" y2="238.0" class="cg"/>
<text x="49" y="242.0" text-anchor="end" class="cm">0</text>
<line x1="58" y1="204.0" x2="758" y2="204.0" class="cg"/>
<text x="49" y="208.0" text-anchor="end" class="cm">2</text>
<line x1="58" y1="170.0" x2="758" y2="170.0" class="cg"/>
<text x="49" y="174.0" text-anchor="end" class="cm">5</text>
<line x1="58" y1="136.0" x2="758" y2="136.0" class="cg"/>
<text x="49" y="140.0" text-anchor="end" class="cm">7</text>
<line x1="58" y1="102.0" x2="758" y2="102.0" class="cg"/>
<text x="49" y="106.0" text-anchor="end" class="cm">10</text>
<line x1="58" y1="68.0" x2="758" y2="68.0" class="cg"/>
<text x="49" y="72.0" text-anchor="end" class="cm">12</text>
<text x="18" y="58" class="cm">million output tokens</text>
<rect x="92.0" y="189.6" width="72.0" height="48.4" fill="#8a4b9b" rx="2"><title>Claude: 3.42 million output tokens</title></rect>
<rect x="92.0" y="107.3" width="72.0" height="82.2" fill="#2a7f7f" rx="2"><title>Qwen: 5.81 million output tokens</title></rect>
<rect x="92.0" y="104.4" width="72.0" height="2.9" fill="#7a8691" rx="2"><title>Other: 0.21 million output tokens</title></rect>
<text x="128.0" y="97.4" text-anchor="middle" class="ct">9.4M</text>
<text x="128.0" y="258" text-anchor="middle" class="ct">Aug</text>
<rect x="232.0" y="208.7" width="72.0" height="29.3" fill="#c65d21" rx="2"><title>DeepSeek: 2.06 million output tokens</title></rect>
<rect x="232.0" y="204.3" width="72.0" height="4.5" fill="#8a4b9b" rx="2"><title>Claude: 0.32 million output tokens</title></rect>
<rect x="232.0" y="129.8" width="72.0" height="74.4" fill="#2a7f7f" rx="2"><title>Qwen: 5.25 million output tokens</title></rect>
<rect x="232.0" y="129.8" width="72.0" height="0.0" fill="#7a8691" rx="2"><title>Other: 0.00 million output tokens</title></rect>
<text x="268.0" y="122.8" text-anchor="middle" class="ct">7.6M</text>
<text x="268.0" y="258" text-anchor="middle" class="ct">Sep</text>
<rect x="372.0" y="115.8" width="72.0" height="122.2" fill="#c65d21" rx="2"><title>DeepSeek: 8.62 million output tokens</title></rect>
<rect x="372.0" y="84.4" width="72.0" height="31.4" fill="#8a4b9b" rx="2"><title>Claude: 2.22 million output tokens</title></rect>
<rect x="372.0" y="79.7" width="72.0" height="4.7" fill="#7a8691" rx="2"><title>Other: 0.33 million output tokens</title></rect>
<text x="408.0" y="72.7" text-anchor="middle" class="ct">11.2M</text>
<text x="408.0" y="258" text-anchor="middle" class="ct">Oct</text>
<rect x="512.0" y="183.5" width="72.0" height="54.5" fill="#c65d21" rx="2"><title>DeepSeek: 3.84 million output tokens</title></rect>
<rect x="512.0" y="118.4" width="72.0" height="65.2" fill="#8a4b9b" rx="2"><title>Claude: 4.60 million output tokens</title></rect>
<rect x="512.0" y="110.9" width="72.0" height="7.4" fill="#3568b8" rx="2"><title>Inkling: 0.52 million output tokens</title></rect>
<text x="548.0" y="103.9" text-anchor="middle" class="ct">9.0M</text>
<text x="548.0" y="258" text-anchor="middle" class="ct">Nov</text>
<rect x="652.0" y="202.3" width="72.0" height="35.7" fill="#8a4b9b" rx="2"><title>Claude: 2.52 million output tokens</title></rect>
<rect x="652.0" y="104.9" width="72.0" height="97.4" fill="#2a7f7f" rx="2"><title>Qwen: 6.88 million output tokens</title></rect>
<rect x="652.0" y="91.1" width="72.0" height="13.8" fill="#3568b8" rx="2"><title>Inkling: 0.97 million output tokens</title></rect>
<rect x="652.0" y="77.7" width="72.0" height="13.4" fill="#b84e17" rx="2"><title>NemoChonk: 0.95 million output tokens</title></rect>
<text x="688.0" y="70.7" text-anchor="middle" class="ct">11.3M</text>
<text x="688.0" y="258" text-anchor="middle" class="ct">Dec</text>
<rect x="35" y="282" width="12" height="12" fill="#c65d21" rx="2"/>
<text x="53" y="292" class="cm">DeepSeek</text>
<rect x="280" y="282" width="12" height="12" fill="#8a4b9b" rx="2"/>
<text x="298" y="292" class="cm">Claude</text>
<rect x="525" y="282" width="12" height="12" fill="#2a7f7f" rx="2"/>
<text x="543" y="292" class="cm">Qwen</text>
<rect x="35" y="307" width="12" height="12" fill="#3568b8" rx="2"/>
<text x="53" y="317" class="cm">Inkling</text>
<rect x="280" y="307" width="12" height="12" fill="#b84e17" rx="2"/>
<text x="298" y="317" class="cm">NemoChonk</text>
<rect x="525" y="307" width="12" height="12" fill="#7a8691" rx="2"/>
<text x="543" y="317" class="cm">Other</text>
</svg>

The biggest individual users were:

| Model | Usage events | Output tokens |
|---|---:|---:|
| `DeepSeek-V4.1-Flash-1017` | 18,609 | 11.5M |
| `claude-opus-5-5` | 15,289 | 9.6M |
| `qwen3.8-flash-next` | 8,211 | 5.8M |
| `custom-qwen3-8-27b` | 4,550 | 3.6M |
| `qwen4-35b-a3b` | 4,265 | 6.9M |
| `DeepSeek-v4.1-Flash-EXL3` | 3,292 | 3.0M |
| `claude-opus-4-8` | 2,105 | 2.7M |
| `inkling-2-mini` | 1,827 | 1.5M |

The long tail is mostly one-off experiments and smaller models. The exact model names are in the [model data CSV](/data/2026-ai-usage-models.csv).

## Personal projects and other work

Project counts are approximate. I assigned each session to one broad area using its working directory and opening prompt, then grouped the work projects rather than naming them.

| Area | Sessions | Where to look |
|---|---:|---|
| Personal website | 15 | [Repo](https://github.com/AdamFerguson/adamferguson.github.com) · [Live site](https://adam-ferguson.com/) |
| Spark lab and home LLM infrastructure | 31 | [spark-lab repo](https://github.com/AdamFerguson/spark-lab) |
| Qwen Tetris | 3 | [Repo](https://github.com/AdamFerguson/qwen-tetris) |
| Portrait workflow | 2 | No public link |

<figure>
  <img src="/images/year-end-usage/qwen-tetris.png" alt="Qwen Tetris game interface showing the board, controls, score, and next pieces" width="680" loading="lazy" />
  <figcaption>Qwen Tetris: a small Python game with keyboard controls, scoring, and persistent high scores.</figcaption>
</figure>

The remaining sessions are a mix of general conversations and **312 work/internal sessions**. I have kept the work project names and any private or financial material out of this post.

## What I would take from the year

AI did not replace my judgment. It changed the shape of the work: less time starting from a blank file, more time reviewing, redirecting, and testing. The biggest surprise was how much the tool mix changed over the year.

The logs are imperfect, but they give a useful picture of how the year actually went.

## How I counted

- The token and surviving-transcript graphs cover **August through December 2026**. The Claude prompt index covers January–December, but **395** indexed sessions have no surviving transcript. Missing data is not zero usage.
- A main session is a top-level conversation. Subagent sessions are counted separately. Nested Claude Code subagent transcripts add to usage events and tokens, but not to the main-session count.
- For Pi and Claude Code, a usage event is a deduplicated assistant response. For Hermes, it is a recorded API call. For Claude, the extractor uses the final usage snapshot for each streamed message.
- Sessions are assigned to months by their start time in UTC. Model usage is attributed to the session's month.
- Antigravity is not in the graphs. I found logs for May 15–17 and December 21, but no reliable session-level model or usage history, so there is no honest number to report.
- I excluded private, financial, and crypto-related sessions. The counts are a privacy-safe subset, not a complete audit of every conversation.
- Token counts are lower bounds where a transcript has missing or zero usage metadata. Claude input-token fields are also unreliable in these logs (many are 2 or 4), so the post graphs output tokens only.

The underlying aggregate data is available as [monthly harness data](/data/2026-ai-usage-monthly-harness.csv), [monthly model data](/data/2026-ai-usage-monthly-models.csv), [project categories](/data/2026-ai-usage-projects.csv), and the [Claude prompt index](/data/2026-claude-prompt-index.csv).
