---
title: What actually works in agent memory
description: Six months of building governed memory systems, running ~10,000 controlled trials, and mapping where accumulated context creates leverage versus where it degrades frontier models.
pubDate: 2026-12-03
---

<div class="wm-meta-bar">
<span>WM-TN-01 · Aditya Vikram Singh · 7 controlled suites, ~10,000+ trials</span>
<span>
<a href="/notes/WM-TN-01-agent-memory.pdf">Download PDF (4 pages)</a>
&nbsp;·&nbsp;
<a href="https://github.com/avs-io/agent-memory-contracts">Agent Memory Contracts (GitHub)</a>
</span>
</div>

The first wave of AI memory products treated memory as storage and search: extract facts, write summaries, and inject top-k matches before the model answers. That architecture made sense when models forgot everything between turns. As frontier models strengthen and context windows widen, raw forgetting stops being the primary bottleneck. The harder problem is **decision quality under accumulated context**.

Over the past six months, I built an open-source memory governance runtime ([Agent Memory Contracts](https://github.com/avs-io/agent-memory-contracts): 23 JSON schemas, 852 collected tests), operated a live multi-model context graph across 146,000+ pages, built a 3,176-entity evidence-grounded decision workbench, and stress-tested seven core memory mechanisms across ~10,000+ controlled trials. Three numbers mark the boundary we mapped:

<div class="wm-stat-grid">
<div class="wm-stat">
<div class="wm-stat-val">+26.7 pts</div>
<p class="wm-stat-cap">Procedural reuse lifts ALFWorld completion from 51.5% to 78.2%.</p>
<p class="wm-stat-prov">274 tasks · 9,864 eps · validated</p>
</div>
<div class="wm-stat">
<div class="wm-stat-val">+20.3 pts</div>
<p class="wm-stat-cap">Veto-field packets beat budget-fitted prose (63.8% vs 43.5%; 65.2% indexed).</p>
<p class="wm-stat-prov">23 clinical cohorts · validated</p>
</div>
<div class="wm-stat is-ochre">
<div class="wm-stat-val">36 vs 50</div>
<p class="wm-stat-cap">Front-loaded industry model trailed blank-page fresh research by 14 pts.</p>
<p class="wm-stat-prov">1 company · 3 memos · single-case</p>
</div>
</div>

<div class="wm-plate">
<div class="wm-plate-head">
<div class="wm-plate-title"><span class="wm-plate-id">Fig. 01</span>Where memory creates real leverage (and what the controls separated)</div>
<span class="wm-tier-void">Validated · multi-suite</span>
</div>
<div class="wm-legend">
<span><i class="wm-sw" style="background:#F7F6F3;"></i>Best demonstrated arm</span>
<span><i class="wm-sw" style="background:#6B706D;"></i>Baseline</span>
<span><i class="wm-sw" style="background:#D4B27A;"></i>Failed superiority (Ochre)</span>
<span><i class="wm-sw" style="background:#E08A72;"></i>Truncation failure (Rust)</span>
</div>
<div class="wm-svg-scroll">
<svg viewBox="0 0 650 228" width="100%" style="width:100%;height:auto;" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Comparison bars for ALFWorld procedural reuse and clinical veto-field compression on full zero-to-100 percent axes">
<text x="0" y="12" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="9.5" font-weight="500">A. Procedural reuse and failure-warning control (ALFWorld, 274 tasks, 9,864 episodes)</text>
<line x1="205" y1="22" x2="205" y2="112" stroke="#3A3E3C" stroke-width="1"/>
<line x1="295" y1="22" x2="295" y2="112" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="385" y1="22" x2="385" y2="112" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="475" y1="22" x2="475" y2="112" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="565" y1="22" x2="565" y2="112" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<text x="0" y="34" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Unaided baseline</text>
<rect x="205" y="25" width="185.4" height="12" fill="#6B706D"/>
<text x="646" y="34" text-anchor="end" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="8.4">51.5%</text>
<text x="0" y="52" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Retrieved success + skip gate</text>
<rect x="205" y="43" width="218.9" height="12" fill="#6B706D"/>
<text x="646" y="52" text-anchor="end" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="8.4">60.8%</text>
<text x="0" y="70" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Retrieved successful trajectory</text>
<rect x="205" y="61" width="268.6" height="12" fill="#D6D9D7"/>
<text x="646" y="70" text-anchor="end" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="8.4">74.6%</text>
<text x="0" y="88" fill="#D4B27A" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Gate + mined failure warnings</text>
<rect x="205" y="79" width="278.6" height="12" fill="#D4B27A"/>
<text x="646" y="88" text-anchor="end" fill="#D4B27A" font-family="IBM Plex Mono, monospace" font-size="8.4">77.4%</text>
<text x="0" y="106" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.6" font-weight="500">Gate + positive hints (control)</text>
<rect x="205" y="97" width="281.5" height="12" fill="#F7F6F3"/>
<text x="646" y="106" text-anchor="end" fill="#F7F6F3" font-family="IBM Plex Mono, monospace" font-size="8.4" font-weight="500">78.2%</text>
<text x="494" y="96" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="7.1">Δ -0.85 pts (stop rule)</text>
<line x1="0" y1="124" x2="650" y2="124" stroke="#262A28" stroke-width="1"/>
<text x="0" y="139" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="9.5" font-weight="500">B. Veto-field structured packets vs. prose (23 clinical-trial cohorts, decision accuracy)</text>
<line x1="205" y1="147" x2="205" y2="215" stroke="#3A3E3C" stroke-width="1"/>
<line x1="295" y1="147" x2="295" y2="215" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="385" y1="147" x2="385" y2="215" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="475" y1="147" x2="475" y2="215" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="565" y1="147" x2="565" y2="215" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<text x="0" y="159" fill="#E08A72" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Original prose memo</text>
<rect x="205" y="150" width="46.8" height="12" fill="#E08A72"/>
<text x="259" y="159" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="7.1">truncates late exceptions</text>
<text x="646" y="159" text-anchor="end" fill="#E08A72" font-family="IBM Plex Mono, monospace" font-size="8.4">13.0%</text>
<text x="0" y="177" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Budget-fitted prose (post-hoc)</text>
<rect x="205" y="168" width="156.6" height="12" fill="#6B706D"/>
<text x="646" y="177" text-anchor="end" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="8.4">43.5%</text>
<text x="0" y="195" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.6" font-weight="500">Veto-field packet (no index)</text>
<rect x="205" y="186" width="229.7" height="12" fill="#F7F6F3"/>
<text x="442" y="195" fill="#9EC5BB" font-family="IBM Plex Mono, monospace" font-size="7.1">+20.3 pts vs fitted prose</text>
<text x="646" y="195" text-anchor="end" fill="#F7F6F3" font-family="IBM Plex Mono, monospace" font-size="8.4" font-weight="500">63.8%</text>
<text x="0" y="212" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="8.6">Frozen indexed packet</text>
<rect x="205" y="203" width="234.7" height="12" fill="#D6D9D7"/>
<text x="646" y="212" text-anchor="end" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="8.4">65.2%</text>
<text x="205" y="226" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="7.2">0%</text>
<text x="295" y="226" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="7.2">25%</text>
<text x="385" y="226" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="7.2">50%</text>
<text x="475" y="226" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="7.2">75%</text>
<text x="565" y="226" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="7.2">100%</text>
</svg>
</div>
<div class="wm-plate-foot">
<span>Shared 0 to 100% axes · one model per suite · post-hoc clinical runs share cohorts</span>
<span>Oct to Dec 2026</span>
</div>
</div>

## 01. Where memory earns its complexity

Blanket skepticism misses how large the upside is once you isolate the right unit of reuse.

**Exact deletion and source lineage.** When a user deletes or supersedes a source document, cached summaries derived from it can keep dead facts alive silently. In [Agent Memory Contracts](https://github.com/avs-io/agent-memory-contracts), every derived artifact is keyed to its exact upstream inputs: remove a source, and downstream state recomputes or drops cleanly. Across 1,280 deletion-integrity questions (32 synthetic streams), dependency invalidation held cleanly under explicit lineage assumptions.

**Procedural reuse (+23.1 to +26.7 pts).** Across 274 held-out ALFWorld tasks (9,864 episodes including corruption checks), simply retrieving a relevant past successful trajectory lifted clean task completion from 51.5% to 74.6%. Pairing retrieval with targeted location guidance pushed completion to 78.2%. Memory pays off sharply when the environment rewards repeating a working procedure.

**Preserving decision-critical veto fields (+20.3 pts over fitted prose).** Across 23 multi-constraint clinical cohorts derived from public trial and drug-label data, long prose routinely buried disqualifying exceptions at the end of a paragraph, collapsing accuracy to 13.0% under truncation. Rewriting prose to fit the token budget lifted it to 43.5%, yet a compact structured packet preserving the known veto fields (serious adverse-event organ systems, sponsor, drug class) verbatim with exceptions still led by more than 20 points (63.8% without an index, 65.2% frozen indexed).

## 02. Three mechanisms where simpler baselines beat Wave 1 memory

Operating a 146,000+ page context graph daily and running head-to-head controls exposed three failure modes that standard retrieval benchmarks rarely measure. In each case, adding memory machinery without controlling *when* and *how* it enters the decision reduced accuracy relative to a simpler baseline.

<div class="wm-plate">
<div class="wm-plate-head">
<div class="wm-plate-title"><span class="wm-plate-id">Fig. 02</span>Where simpler baselines beat front-loaded memory, summaries, and routing</div>
<span class="wm-tier-void">Validated · controlled comparators</span>
</div>
<div class="wm-svg-scroll">
<svg viewBox="0 0 650 156" width="100%" style="width:100%;height:auto;" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Three comparison panels showing fresh drafting beating front-loaded world model, raw text beating summaries, and broadcast beating two-hop routing">
<text x="0" y="12" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.6" font-weight="500">A. Industry world model</text>
<text x="0" y="23" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="6.9">1 public company · rubric / 60</text>
<line x1="0" y1="34" x2="0" y2="124" stroke="#3A3E3C" stroke-width="1"/>
<line x1="74" y1="34" x2="74" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="148" y1="34" x2="148" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<text x="0" y="45" fill="#D4B27A" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Front-loaded model (stale default)</text>
<rect x="0" y="49" width="88.8" height="11" fill="#D4B27A"/>
<text x="198" y="58" text-anchor="end" fill="#D4B27A" font-family="IBM Plex Mono, monospace" font-size="8.2">36/60</text>
<text x="0" y="75" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Raw primary archive</text>
<rect x="0" y="79" width="113.5" height="11" fill="#6B706D"/>
<text x="198" y="88" text-anchor="end" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="8.2">46/60</text>
<text x="0" y="105" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="7.8" font-weight="500">Blank-page fresh agent</text>
<rect x="0" y="109" width="123.3" height="11" fill="#F7F6F3"/>
<text x="198" y="118" text-anchor="end" fill="#F7F6F3" font-family="IBM Plex Mono, monospace" font-size="8.2" font-weight="500">50/60</text>
<text x="0" y="136" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">0</text>
<text x="74" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">30</text>
<text x="148" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">60</text>
<text x="0" y="150" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.2">Fresh caught lease accounting shift.</text>
<line x1="211" y1="4" x2="211" y2="152" stroke="#262A28" stroke-width="1"/>
<text x="223" y="12" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.6" font-weight="500">B. Summaries vs. raw text</text>
<text x="223" y="23" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="6.9">1,280 Qs · 32 streams · acc.</text>
<line x1="223" y1="34" x2="223" y2="124" stroke="#3A3E3C" stroke-width="1"/>
<line x1="297" y1="34" x2="297" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="371" y1="34" x2="371" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<text x="223" y="45" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Same routing, no summaries</text>
<rect x="223" y="49" width="76.4" height="11" fill="#6B706D"/>
<text x="421" y="58" text-anchor="end" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="8.2">0.516</text>
<text x="223" y="75" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Dependency-keyed summaries</text>
<rect x="223" y="79" width="81.4" height="11" fill="#9E9E9C"/>
<text x="421" y="88" text-anchor="end" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="8.2">0.550</text>
<text x="223" y="105" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="7.8" font-weight="500">Reranked surviving raw text</text>
<rect x="223" y="109" width="89.8" height="11" fill="#F7F6F3"/>
<text x="421" y="118" text-anchor="end" fill="#F7F6F3" font-family="IBM Plex Mono, monospace" font-size="8.2" font-weight="500">0.607</text>
<text x="223" y="136" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">0.0</text>
<text x="297" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">0.5</text>
<text x="371" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">1.0</text>
<text x="223" y="150" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.2">Summaries smoothed multi-hop joins.</text>
<line x1="434" y1="4" x2="434" y2="152" stroke="#262A28" stroke-width="1"/>
<text x="446" y="12" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.6" font-weight="500">C. Cross-agent routing</text>
<text x="446" y="23" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="6.9">HiddenBench · 60 scenarios</text>
<line x1="446" y1="34" x2="446" y2="124" stroke="#3A3E3C" stroke-width="1"/>
<line x1="520" y1="34" x2="520" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<line x1="594" y1="34" x2="594" y2="124" stroke="#262A28" stroke-width="1" stroke-dasharray="2,2"/>
<text x="446" y="45" fill="#E08A72" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Proposed two-hop router</text>
<rect x="446" y="49" width="115.9" height="11" fill="#E08A72"/>
<text x="646" y="58" text-anchor="end" fill="#E08A72" font-family="IBM Plex Mono, monospace" font-size="8.2">78.3%</text>
<text x="446" y="75" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.8">Ordinary hybrid retrieval</text>
<rect x="446" y="79" width="133.2" height="11" fill="#6B706D"/>
<text x="646" y="88" text-anchor="end" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="8.2">90.0%</text>
<text x="446" y="105" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="7.8" font-weight="500">Broadcast all / Oracle selector</text>
<rect x="446" y="109" width="140.6" height="11" fill="#F7F6F3"/>
<text x="646" y="118" text-anchor="end" fill="#F7F6F3" font-family="IBM Plex Mono, monospace" font-size="8.2" font-weight="500">95.0%</text>
<text x="446" y="136" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">0%</text>
<text x="520" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">50%</text>
<text x="594" y="136" text-anchor="middle" fill="#5F6461" font-family="IBM Plex Mono, monospace" font-size="6.8">100%</text>
<text x="446" y="150" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.2">Router pruned shared-entity clues.</text>
</svg>
</div>
<div class="wm-plate-foot">
<span>Full zero-origin axes · Panel A is a single-case trace (partially inferable receipts)</span>
<span>Ochre: anchoring · Rust: pruned</span>
</div>
</div>

### The empirical map across all seven suites

<div class="wm-table-wrap">
<table class="wm-map">
<thead>
<tr>
<th style="width:26%;">Suite and scope</th>
<th style="width:37%;">Measured result</th>
<th style="width:37%;">Engineering decision</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Procedural reuse &amp; gating</strong><br><span class="meta">ALFWorld · 274 tasks, 9,864 eps</span><br><span class="wm-pill wm-pill-res">Clear leverage</span></td>
<td>Unaided <strong>51.5%</strong> → retrieved success <strong>74.6%</strong> → gate + positive hints <strong>78.2%</strong> (warnings <strong>77.4%</strong>; gate only <strong>60.8%</strong>).</td>
<td>Ship selective trajectory reuse. Cut failure-warning mining after positive-hint control matched it (-0.85 pts, 95% CI [-3.65, +1.82]).</td>
</tr>
<tr>
<td><strong>Veto-field compression</strong><br><span class="meta">23 clinical-trial cohorts</span><br><span class="wm-pill wm-pill-res">Clear leverage</span></td>
<td>Raw prose <strong>13.0%</strong> → fitted prose <strong>43.5%</strong> → unindexed packet <strong>63.8%</strong> → frozen indexed <strong>65.2%</strong>.</td>
<td>Preserve known disqualifying fields and exceptions verbatim with sources. Scope to repeatable decision classes, not query-blind magic.</td>
</tr>
<tr>
<td><strong>Deletion-aware summaries</strong><br><span class="meta">1,280 Qs · 32 synthetic streams</span><br><span class="wm-pill wm-pill-arch">Boundary mapped</span></td>
<td>Keyed summaries <strong>0.550</strong> vs no summaries <strong>0.516</strong>; reranked surviving raw text led at <strong>0.607</strong>.</td>
<td>Keep dependency-keyed invalidation for deletion safety. Prefer surviving raw passages over summaries on multi-hop entity joins.</td>
</tr>
<tr>
<td><strong>Front-loaded world model</strong><br><span class="meta">1 public company · 3 memos</span><br><span class="wm-pill wm-pill-ochre">Anchoring failure</span></td>
<td>Front-loaded world model <strong>36/60</strong>; raw archive <strong>46/60</strong>; blank-page fresh research <strong>50/60</strong>.</td>
<td>Raw archive recovered counterparty evidence fresh missed. Move prior checks after independent drafting so defaults cannot anchor.</td>
</tr>
<tr>
<td><strong>Cross-agent routing</strong><br><span class="meta">HiddenBench · 60 scenarios</span><br><span class="wm-pill wm-pill-rust">Killed by control</span></td>
<td>Broadcast all <strong>95.0%</strong>; oracle <strong>95.0%</strong>; hybrid retrieval <strong>90.0%</strong>; two-hop router <strong>78.3%</strong>.</td>
<td>Defer routing until true context saturation. Reading all short messages beat filtering even with paraphrased distractors.</td>
</tr>
<tr>
<td><strong>History-guided cache search</strong><br><span class="meta">Apple Silicon · 5 seeds × 40 evals</span><br><span class="wm-pill wm-pill-rust">Killed by control</span></td>
<td>Led plain MAP-Elites on 3/5 seeds, trailed by <strong>1.32</strong> utility pts overall, slower every seed; <strong>0/10</strong> met all constraints.</td>
<td>Keep archive diversity over rich proposer history. Hand-built mixed-precision cache hit <strong>1.00</strong> recall at 186.6 MiB vs <strong>0</strong> for early eviction.</td>
</tr>
<tr>
<td><strong>Evidence-grounded matching</strong><br><span class="meta">6 decisions · 3,176-entity base</span><br><span class="wm-pill wm-pill-arch">Boundary mapped</span></td>
<td>Ordinary reasoner <strong>7/18</strong> direct matches; curated system <strong>5/10</strong>. Draft check: raw <strong>0/2</strong>, checked <strong>1/2</strong>, edited <strong>2/2</strong>.</td>
<td>Use provenance checks to catch subtle claim inflation in drafts; tune recall versus precision explicitly by decision cost.</td>
</tr>
</tbody>
</table>
</div>

## 03. How memory quietly degrades judgment in production

The headline failure modes in agent memory are rarely dramatic crashes. They are quiet distortions that leave outputs looking polished while steering the underlying judgment off course.

**Polite defaults outrank fresh evidence.** In our prospective public-company diligence test, the blank-page agent caught a lease-accounting shift in the latest earnings call (50/60). The world-model-assisted agent had cross-company links and double-counting checks yet scored 36/60. Trace inspection isolated one polite line in its brief: a suggested default inherited from prior work on a peer company. An analyst knows how to challenge a colleague's opinion. A pre-filled default looks like part of the form. Meanwhile, the raw primary archive (46/60) recovered counterparty links the fresh run missed, showing that *when* history enters matters as much as what gets retrieved.

**Memory graphs manufacture self-corroboration.** Auditing our live 146,000+ page context graph caught earlier assistant hypotheses re-entering the fact table as "reported statements." On Monday, an agent speculates that a vendor revised pricing terms. By Thursday, retrieval surfaces a note stating that an earlier record reported the change. Two distinct phrasings now sit in context while independent primary witnesses remain zero. Without hard separation between primary evidence and model inference, long-lived memory stores quietly amplify their own hallucinations. The same drift appeared in our 3,176-entity workbench, where unverified drafts stretched published posts into claims about internal tests.

## 04. Four popular claims our controls killed early

A recurring trap in applied AI is shipping a complex memory layer whose headline gain actually belongs to a simpler ingredient underneath. Running strict head-to-head controls let us cut four fashionable claims before building product debt around them:

- **Mined failure warnings (ALFWorld):** Layering mined failure warnings onto a skip gate hit 77.4%, an easy story to sell as "learning from failure." Handing the exact same location cue as neutral positive guidance hit **78.2%** (-0.85 pts, 95% CI [-3.65, +1.82]), firing the registered stop rule. The skip gate alone (60.8%) discarded useful trajectories. Clean success reuse did the real work.
- **Premature cross-agent routing (HiddenBench):** Across 60 multi-stream scenarios (32 streams), broadcasting everything hit **95.0%** (tying the oracle) and ordinary hybrid retrieval hit **90.0%**. Our two-hop router dropped to **78.3%** by pruning clues that mentioned entities already named in the setup. Even under paraphrased distractors, broadcast won. Routing only pays off past context overflow.
- **History-heavy search proposers (Apple Silicon KV search):** Under 40 matched verifier evaluations per arm across 5 seeds, feeding rich search history led plain MAP-Elites on 3/5 seeds but trailed by **1.32 utility points** overall, ran slower on every seed, and yielded 0/10 fully compliant finalists. A hand-built mixed-precision baseline retained the full sequence and hit **1.00** recall at 186.6 MiB while early token eviction scored zero.
- **"Query-blind" compression claims (Clinical cohorts):** Our audit of the 65.2% vs 13.0% clinical win caught that the same author designed both the packet schema and the grading questions, aligning columns with the rubric. That sharpened the product insight immediately: structured compression is a durable +20 pt edge for *known veto fields*, not universal black-box compression.

## 05. Where the market is moving: Wave 2 memory

Wave 1 of agent memory optimized for **accumulation**: capture more events, compress into summaries, and inject earlier in the prompt. Independent work across the literature is now hitting the same boundary we measured. Batu El et al. showed that exposing design agents to prior designs can underperform ignoring them. Ziming Li et al. showed that the exact same rollout-compute signal can flip sign across tasks. Newer methods on prediction-error memory updates (AdMem), regression-gated edits (GUARD), and representational anchoring in pretraining (Geometric Imprinting) converge on one shift: uncontrolled reuse hurts as often as it helps.

The durable layer ahead is not a larger vector store. It is a **decision-control and verification layer**.

## 06. The architecture we are building toward

Everything we built and cut over six months narrows to one architectural separation: keep prior beliefs out of initial discovery, and bring accumulated experience in afterward as falsifiable, source-linked checks.

<div class="wm-plate">
<div class="wm-plate-head">
<div class="wm-plate-title"><span class="wm-plate-id">Fig. 03</span>Wave 1 front-loaded injection versus Wave 2 post-draft verification</div>
<span class="wm-tier-arch">Working architecture</span>
</div>
<div class="wm-svg-scroll">
<svg viewBox="0 0 650 176" width="100%" style="width:100%;height:auto;" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Architecture diagram comparing Wave 1 front-loaded injection against Wave 2 independent first pass plus post-draft falsifiable verification">
<text x="0" y="13" fill="#D4B27A" font-family="IBM Plex Mono, monospace" font-size="7.4" font-weight="500">Wave 1 · Front-loaded injection (anchoring risk)</text>
<rect x="0" y="22" width="166" height="44" rx="2" fill="#171A19" stroke="#8A6420" stroke-width="1"/>
<text x="10" y="39" fill="#D4B27A" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">Prior conclusions &amp; defaults</text>
<text x="10" y="54" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="6.9">injected before reading source</text>
<line x1="172" y1="44" x2="196" y2="44" stroke="#5F6461" stroke-width="1.5" stroke-linecap="round"/>
<polyline points="191,40 197,44 191,48" fill="none" stroke="#5F6461" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<rect x="204" y="22" width="194" height="44" rx="2" fill="#171A19" stroke="#262A28" stroke-width="1"/>
<text x="214" y="39" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">Model reads source under prior frame</text>
<text x="214" y="54" fill="#8E928F" font-family="IBM Plex Mono, monospace" font-size="6.9">polite defaults look like part of form</text>
<line x1="404" y1="44" x2="428" y2="44" stroke="#5F6461" stroke-width="1.5" stroke-linecap="round"/>
<polyline points="423,40 429,44 423,48" fill="none" stroke="#5F6461" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<rect x="436" y="22" width="214" height="44" rx="2" fill="#241E15" stroke="#8A6420" stroke-width="1"/>
<line x1="436" y1="22" x2="436" y2="66" stroke="#D4B27A" stroke-width="2.5"/>
<text x="447" y="39" fill="#D4B27A" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">Anchored decision (36 / 60)</text>
<text x="447" y="54" fill="#D6D9D7" font-family="IBM Plex Mono, monospace" font-size="6.9">stale assumption survives contradiction</text>
<line x1="0" y1="84" x2="650" y2="84" stroke="#262A28" stroke-width="1" stroke-dasharray="3,3"/>
<text x="0" y="102" fill="#9EC5BB" font-family="IBM Plex Mono, monospace" font-size="7.4" font-weight="500">Wave 2 · Independent first pass + post-draft verification</text>
<rect x="0" y="111" width="144" height="54" rx="2" fill="#171A19" stroke="#3A3E3C" stroke-width="1"/>
<text x="10" y="128" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">1. Independent draft</text>
<text x="10" y="142" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">Primary sources only;</text>
<text x="10" y="154" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">prior beliefs held back</text>
<line x1="150" y1="138" x2="170" y2="138" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round"/>
<polyline points="165,134 171,138 165,142" fill="none" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<rect x="177" y="111" width="122" height="54" rx="2" fill="#171A19" stroke="#3A3E3C" stroke-width="1"/>
<text x="187" y="128" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">2. Sign-aware gate</text>
<text x="187" y="142" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">Predict if reuse helps</text>
<text x="187" y="154" fill="#8E928F" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">before opening archive</text>
<line x1="305" y1="138" x2="325" y2="138" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round"/>
<polyline points="320,134 326,138 320,142" fill="none" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<rect x="332" y="111" width="154" height="54" rx="2" fill="#171A19" stroke="#3D6A65" stroke-width="1"/>
<text x="342" y="128" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">3. Falsifiable checks</text>
<text x="342" y="142" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">Verbatim veto fields +</text>
<text x="342" y="154" fill="#D6D9D7" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">source-linked questions</text>
<line x1="492" y1="138" x2="512" y2="138" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round"/>
<polyline points="507,134 513,138 507,142" fill="none" stroke="#9EC5BB" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
<rect x="519" y="111" width="131" height="54" rx="2" fill="#16221F" stroke="#3D6A65" stroke-width="1"/>
<line x1="519" y1="111" x2="519" y2="165" stroke="#9EC5BB" stroke-width="2.5"/>
<text x="529" y="128" fill="#9EC5BB" font-family="Inter Variable, Inter, sans-serif" font-size="8.4" font-weight="500">4. Free to disagree</text>
<text x="529" y="142" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">Verify witness, revise,</text>
<text x="529" y="154" fill="#F7F6F3" font-family="Inter Variable, Inter, sans-serif" font-size="7.5">or dismiss cleanly</text>
</svg>
</div>
<div class="wm-plate-foot">
<span>Primary sources separated from inference · reversible checks · weights unchanged</span>
<span>Target experiment · Q1 2027</span>
</div>
</div>

1. **Draft fresh first.** Let the human or frontier agent commit to an independent view straight from primary sources, with prior conclusions completely out of view.
2. **Carry checks, not opinions.** Surface prior lessons after commitment as falsifiable questions ("Did lease accounting shift this quarter, and which footnote confirms it?") alongside verbatim veto fields.
3. **Compete against fresh compute.** Benchmark every memory intervention explicitly against always reusing, always starting fresh, and spending the same compute on parallel fresh rollouts.

> The memory system worth building does not try to out-remember you or silently fill in your blanks. It preserves your veto fields verbatim, hands you the sharpest check that could overturn your draft, points straight to the primary witness, and leaves you completely free to disagree.

### Three frontier questions I am comparing notes on in San Francisco (Feb to Mar 2027)

<div class="wm-q-grid">
<div class="wm-q-card">
<p class="wm-q-tag">01 · Proactive silence</p>
<p>What is the cleanest negative example for a personal memory system, where an accurate recollection genuinely ought to stay unsaid?</p>
</div>
<div class="wm-q-card">
<p class="wm-q-tag">02 · Handoff boundaries</p>
<p>In diligence, coding, or voice workflows, which piece of an earlier run should stay hidden until an independent view is formed?</p>
</div>
<div class="wm-q-card">
<p class="wm-q-tag">03 · Pre-retrieval gating</p>
<p>What lightweight signal available before opening an archive reliably predicts whether past experience will help or bias the next call?</p>
</div>
</div>

---

**Selected references & code:** [Agent Memory Contracts](https://github.com/avs-io/agent-memory-contracts) · [Multi-Agent Transactive Memory](https://arxiv.org/abs/2606.19911) · [HiddenBench](https://arxiv.org/abs/2505.11556) · [KIVI](https://proceedings.mlr.press/v235/liu24bz.html) · Batu El et al., [Inefficiencies of Meta Agents for Agent Design](https://arxiv.org/abs/2510.06711) · Ziming Li et al., [Same Signal, Opposite Meaning](https://arxiv.org/abs/2605.06908) · Runzhe Wang et al., [AdMem](https://arxiv.org/abs/2611.20605) · Minghe Zhang et al., [GUARD](https://arxiv.org/abs/2611.23476) · Michael Poli & Armin W. Thomas, [Geometric Imprinting](https://www.radicalnumerics.ai/blog/geometric-imprinting-pretraining).

Local logs and traces available on request. [Download the formatted 4-page PDF (/notes/WM-TN-01-agent-memory.pdf)](/notes/WM-TN-01-agent-memory.pdf).
