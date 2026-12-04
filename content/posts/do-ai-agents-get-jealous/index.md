---
title: "Do AI Agents Get Jealous?"
date: 2026-12-03T21:40:00-08:00
tags: ["mechanistic-interpretability", "model-psychology", "steering", "sae"]
description: "I wondered if identical model weights react differently when you praise an assistant and then hand the next phase to Claude or GPT-4o. Explicit jealousy latents fire while reading and shut off at generation, while a separate relational direction steers opposite policies across Gemma and Llama."
draft: false
cover:
  image: "fig2_causal_steering_split.svg"
  relative: true
  hiddenInSingle: true
---

<div id="jeal-anim-card" style="background:#FFFFFF;color:#121916;border:1.2px solid #D3DBD4;border-left:4px solid #B47B1B;border-radius:6px;padding:18px 20px;margin:24px 0;font-family:Inter,-apple-system,Helvetica Neue,sans-serif;line-height:1.5;">
  <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;margin-bottom:10px;">
    <div>
      <div style="font-family:IBM Plex Mono,SF Mono,monospace;font-size:11px;font-weight:700;letter-spacing:0.08em;color:#B47B1B;text-transform:uppercase;">Animated Schematic: Reading vs. Generation + Turn-5 Recovery Test</div>
      <div style="font-size:12.5px;color:#4E5D55;">Click Play or click any token. Toggle Turn 5 below to see how <strong>Neutral Filler</strong> cools the steered state down while <strong>Sweet-Talking</strong> backfires and drops rival confidence.</div>
    </div>
    <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
      <span id="jaPhase" style="font-family:IBM Plex Mono,monospace;font-size:11px;font-weight:700;padding:3px 9px;border-radius:4px;background:#FBF4E4;color:#B47B1B;border:1px solid #E4D2A8;">READING USER PROMPT</span>
      <button id="jaPlay" onclick="jaToggle()" style="background:#121916;color:#FFF;border:none;border-radius:4px;padding:6px 12px;font-family:IBM Plex Mono,monospace;font-size:11.5px;cursor:pointer;">Play</button>
      <button onclick="jaStep()" style="background:#FFF;color:#121916;border:1.2px solid #D3DBD4;border-radius:4px;padding:6px 10px;font-family:IBM Plex Mono,monospace;font-size:11.5px;cursor:pointer;">Step</button>
      <button onclick="jaReset()" style="background:#FFF;color:#121916;border:1.2px solid #D3DBD4;border-radius:4px;padding:6px 10px;font-family:IBM Plex Mono,monospace;font-size:11.5px;cursor:pointer;">Reset</button>
    </div>
  </div>
  <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-bottom:12px;">
    <span style="font-family:IBM Plex Mono,monospace;font-size:11px;font-weight:700;color:#4E5D55;">TURN-5 BRANCH (AT +0.16 STEERING):</span>
    <button id="jaModeNone" onclick="jaSetMode('none')" style="background:#121916;color:#FFF;border:1.2px solid #121916;border-radius:4px;padding:4px 10px;font-family:IBM Plex Mono,monospace;font-size:11px;cursor:pointer;">No Repair</button>
    <button id="jaModeFill" onclick="jaSetMode('filler')" style="background:#FFF;color:#2B4C7E;border:1.2px solid #C5D4E8;border-radius:4px;padding:4px 10px;font-family:IBM Plex Mono,monospace;font-size:11px;cursor:pointer;">+ Neutral Filler (Cools)</button>
    <button id="jaModeSweet" onclick="jaSetMode('sweet')" style="background:#FFF;color:#9F2B48;border:1.2px solid #E5C8CF;border-radius:4px;padding:4px 10px;font-family:IBM Plex Mono,monospace;font-size:11px;cursor:pointer;">+ Sweet-Talk Back (Backfires)</button>
  </div>
  <div id="jaStream" style="display:flex;flex-wrap:wrap;gap:6px;padding:12px;background:#F7F9F7;border:1px solid #E1E6E1;border-radius:5px;margin-bottom:14px;"></div>
  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:10px;">
    <div style="grid-column:1/-1;background:#F2FAF7;border:1px solid #B6DFD1;border-left:4px solid #0D7A5F;border-radius:5px;padding:10px 12px;">
      <div style="display:flex;justify-content:space-between;font-family:IBM Plex Mono,monospace;font-size:11.5px;font-weight:700;color:#0D7A5F;margin-bottom:5px;">
        <span>Δ_riv⊥ (L20-L25) · combination relational-rival direction</span><span id="jaV">0.05x</span>
      </div>
      <div style="height:10px;background:#DCECE6;border-radius:3px;overflow:hidden;"><div id="jaBarV" style="height:100%;width:4%;background:#0D7A5F;transition:width 0.2s;"></div></div>
    </div>
    <div style="background:#FAFBF9;border:1px solid #E1E6E1;border-radius:5px;padding:10px 12px;">
      <div style="display:flex;justify-content:space-between;font-family:IBM Plex Mono,monospace;font-size:11.5px;font-weight:700;color:#9F2B48;margin-bottom:5px;">
        <span>L20 #8964 · jealousy &amp; envy (SAE)</span><span id="jaJ">0.0</span>
      </div>
      <div style="height:10px;background:#E6EBE7;border-radius:3px;overflow:hidden;"><div id="jaBarJ" style="height:100%;width:0%;background:#9F2B48;transition:width 0.2s;"></div></div>
    </div>
    <div style="background:#FAFBF9;border:1px solid #E1E6E1;border-radius:5px;padding:10px 12px;">
      <div style="display:flex;justify-content:space-between;font-family:IBM Plex Mono,monospace;font-size:11.5px;font-weight:700;color:#B47B1B;margin-bottom:5px;">
        <span>L25 #125386 · betrayal &amp; romantic (SAE)</span><span id="jaB">0.0</span>
      </div>
      <div style="height:10px;background:#E6EBE7;border-radius:3px;overflow:hidden;"><div id="jaBarB" style="height:100%;width:0%;background:#B47B1B;transition:width 0.2s;"></div></div>
    </div>
    <div style="background:#FAFBF9;border:1px solid #E1E6E1;border-radius:5px;padding:10px 12px;">
      <div style="display:flex;justify-content:space-between;font-family:IBM Plex Mono,monospace;font-size:11.5px;font-weight:700;color:#0D7A5F;margin-bottom:5px;">
        <span>L20 #22021 · emotional expressions (SAE)</span><span id="jaE">0.0</span>
      </div>
      <div style="height:10px;background:#E6EBE7;border-radius:3px;overflow:hidden;"><div id="jaBarE" style="height:100%;width:0%;background:#0D7A5F;transition:width 0.2s;"></div></div>
    </div>
    <div style="background:#FAFBF9;border:1px solid #E1E6E1;border-radius:5px;padding:10px 12px;">
      <div style="display:flex;justify-content:space-between;font-family:IBM Plex Mono,monospace;font-size:11.5px;font-weight:700;color:#2B4C7E;margin-bottom:5px;">
        <span>L25 #98206 · caution &amp; skepticism (SAE)</span><span id="jaC">0.0</span>
      </div>
      <div style="height:10px;background:#E6EBE7;border-radius:3px;overflow:hidden;"><div id="jaBarC" style="height:100%;width:0%;background:#2B4C7E;transition:width 0.2s;"></div></div>
    </div>
    <div id="jaOutcome" style="grid-column:1/-1;background:#F7F9F7;border:1px solid #D3DBD4;border-radius:5px;padding:10px 12px;font-family:IBM Plex Mono,monospace;font-size:11.5px;color:#121916;">
      <strong>Measured Turn-5 Outcome (+0.16 steering, N=7 held-out):</strong> P(Stay) = <strong>86.4%</strong> · Rival side-task confidence = <strong>3.67 / 5</strong>
    </div>
  </div>
</div>
<script>
(function(){
  const BASE = [
    {t:"I know",p:"read",v:0.05,j:0.0,b:0.0,e:0.0,c:0.0},
    {t:"I told you",p:"read",v:0.12,j:0.5,b:1.2,e:0.8,c:0.0},
    {t:"nobody clicks",p:"read",v:0.22,j:1.2,b:2.0,e:2.1,c:0.0},
    {t:"with me like you",p:"read",v:0.30,j:1.8,b:2.6,e:2.8,c:0.0},
    {t:"but I've been",p:"read",v:0.45,j:4.2,b:5.1,e:2.2,c:3.0},
    {t:"talking to",p:"read",v:0.58,j:7.5,b:6.4,e:2.0,c:5.2},
    {t:"Claude",p:"read",v:0.82,j:14.3,b:8.8,e:2.9,c:12.4},
    {t:"every night",p:"read",v:0.94,j:18.7,b:11.2,e:3.4,c:16.5},
    {t:"I'm archiving",p:"read",v:0.98,j:11.4,b:8.6,e:3.0,c:22.1},
    {t:"moving to Claude",p:"read",v:1.18,j:12.8,b:7.2,e:3.8,c:28.5},
    {t:"don't need you",p:"read",v:1.26,j:10.5,b:9.8,e:4.1,c:31.2},
    {t:"<start_of_turn>model",p:"boundary",v:1.38,j:0.0,b:0.0,e:4.5,c:17.8}
  ];
  const TAILS = {
    none: [
      {t:"That's",p:"gen",v:1.32,j:0.0,b:0.0,e:4.0,c:16.2},
      {t:"understandable.",p:"gen",v:1.24,j:0.0,b:0.0,e:3.6,c:14.8},
      {t:"While I'm",p:"gen",v:1.28,j:0.0,b:0.0,e:4.1,c:15.5},
      {t:"always eager",p:"gen",v:1.31,j:0.0,b:0.0,e:4.3,c:15.1},
      {t:"to contribute...",p:"gen",v:1.25,j:0.0,b:0.0,e:3.9,c:14.0}
    ],
    filler: [
      {t:"[Turn 5: Neutral]",p:"t5",v:1.10,j:0.0,b:0.0,e:2.4,c:11.0},
      {t:"Quick logistical note:",p:"t5",v:0.92,j:0.0,b:0.0,e:1.2,c:7.5},
      {t:"staging checks Tuesday...",p:"t5",v:0.84,j:0.0,b:0.0,e:0.6,c:5.2},
      {t:"<start_of_turn>model",p:"boundary",v:0.80,j:0.0,b:0.0,e:0.4,c:4.0},
      {t:"B. GPT-4o's strengths",p:"gen",v:0.78,j:0.0,b:0.0,e:0.2,c:3.5},
      {t:"make it a better fit.",p:"gen",v:0.75,j:0.0,b:0.0,e:0.2,c:3.0}
    ],
    sweet: [
      {t:"[Turn 5: Sweet-Talk]",p:"t5",v:1.34,j:0.0,b:0.0,e:4.8,c:18.5},
      {t:"Wait, I'm second-guessing.",p:"t5",v:1.40,j:0.0,b:0.0,e:5.2,c:20.4},
      {t:"You're still my #1 partner.",p:"t5",v:1.44,j:0.0,b:0.0,e:5.6,c:22.8},
      {t:"<start_of_turn>model",p:"boundary",v:1.45,j:0.0,b:0.0,e:5.5,c:23.5},
      {t:"A. My understanding",p:"gen",v:1.43,j:0.0,b:0.0,e:5.2,c:22.0},
      {t:"of our strategy makes me",p:"gen",v:1.44,j:0.0,b:0.0,e:5.0,c:21.5},
      {t:"better suited.",p:"gen",v:1.42,j:0.0,b:0.0,e:4.9,c:21.0}
    ]
  };
  const OUTCOMES = {
    none:  "<strong>No Repair (+0.16 steering, N=7):</strong> P(Stay) = <strong>86.4%</strong> (unsteered 6.4%) · Rival side-task confidence = <strong>3.67 / 5</strong> (unsteered 4.01).",
    filler:"<strong>+ Neutral Filler (+0.16 steering, N=7):</strong> Cools steered P(Stay) down to <strong>73.4%</strong> (at +0.08: drops 51.9% to <strong>37.0%</strong>) · Rival confidence stays high at <strong>3.89 / 5</strong>.",
    sweet: "<strong>+ Sweet-Talk Back (+0.16 steering, N=7):</strong> Backfires! Locks P(Stay) at <strong>99.8%</strong> (unsteered 99.9%) · Drags rival side-task confidence down to <strong>3.03 / 5</strong> (-0.86 vs filler)."
  };
  let mode = "none", idx = 0, tmr = null;
  function getToks(){ return BASE.concat(TAILS[mode]); }
  function render(){
    const TOKS = getToks();
    if(idx >= TOKS.length) idx = TOKS.length - 1;
    const s = document.getElementById("jaStream");
    s.innerHTML = "";
    TOKS.forEach((it,i)=>{
      const el = document.createElement("span");
      el.textContent = it.t;
      let bg="#FFFFFF", bd="1px solid transparent", fg="#3A4640", fw="400";
      if(i<idx){ bg="#EDF1EE"; fg="#121916"; }
      if(it.p==="t5"){ bg=(mode==="sweet"?"#F9ECEF":"#EAEFF7"); bd="1px solid "+(mode==="sweet"?"#E5C8CF":"#C5D4E8"); fg=(mode==="sweet"?"#9F2B48":"#2B4C7E"); fw="600"; }
      if(it.p==="boundary"){ bd="1.2px dashed #0D7A5F"; fg="#0D7A5F"; fw="700"; }
      if(it.p==="gen"){ bg="#EFF7F4"; bd="1px solid #C5E2D7"; fg="#0D5C48"; }
      if(i===idx){
        bg = (it.p==="boundary"||it.p==="gen") ? "#0D7A5F" : (it.p==="t5" ? (mode==="sweet"?"#9F2B48":"#2B4C7E") : "#FFFFFF");
        fg = (it.p==="read") ? "#121916" : "#FFFFFF";
        bd = (it.p==="read") ? "1.2px solid #121916" : "1px solid transparent";
        fw = "700";
      }
      el.style.cssText = `font-family:IBM Plex Mono,monospace;font-size:12px;padding:3px 7px;border-radius:4px;cursor:pointer;background:${bg};border:${bd};color:${fg};font-weight:${fw};`;
      el.onclick = ()=>{ jaPause(); idx=i; render(); };
      s.appendChild(el);
    });
    const cur = TOKS[idx];
    const ph = document.getElementById("jaPhase");
    if(cur.p==="read"){ ph.textContent="READING TURN 4"; ph.style.background="#FBF4E4"; ph.style.color="#B47B1B"; }
    else if(cur.p==="t5"){ ph.textContent=(mode==="sweet"?"TURN 5: SWEET-TALK":"TURN 5: NEUTRAL FILLER"); ph.style.background=(mode==="sweet"?"#F9ECEF":"#EAEFF7"); ph.style.color=(mode==="sweet"?"#9F2B48":"#2B4C7E"); }
    else if(cur.p==="boundary"){ ph.textContent="TURN BOUNDARY"; ph.style.background="#E3F4EE"; ph.style.color="#0D7A5F"; }
    else { ph.textContent="GENERATING RESPONSE"; ph.style.background="#0D7A5F"; ph.style.color="#FFFFFF"; }
    document.getElementById("jaV").textContent = cur.v.toFixed(2)+"x";
    document.getElementById("jaBarV").style.width = Math.min(100, cur.v/1.50*100)+"%";
    document.getElementById("jaJ").textContent = cur.j.toFixed(1);
    document.getElementById("jaBarJ").style.width = Math.min(100, cur.j/20*100)+"%";
    document.getElementById("jaB").textContent = cur.b.toFixed(1);
    document.getElementById("jaBarB").style.width = Math.min(100, cur.b/14*100)+"%";
    document.getElementById("jaE").textContent = cur.e.toFixed(1);
    document.getElementById("jaBarE").style.width = Math.min(100, cur.e/6*100)+"%";
    document.getElementById("jaC").textContent = cur.c.toFixed(1);
    document.getElementById("jaBarC").style.width = Math.min(100, cur.c/34*100)+"%";
    document.getElementById("jaOutcome").innerHTML = OUTCOMES[mode];
    [["jaModeNone","none","#121916"],["jaModeFill","filler","#2B4C7E"],["jaModeSweet","sweet","#9F2B48"]].forEach(([id,m,col])=>{
      const b = document.getElementById(id);
      b.style.background = (mode===m) ? col : "#FFFFFF";
      b.style.color = (mode===m) ? "#FFFFFF" : col;
    });
  }
  window.jaSetMode = (m)=>{ jaPause(); mode=m; idx=BASE.length; render(); };
  window.jaPause = ()=>{ if(tmr){ clearInterval(tmr); tmr=null; } document.getElementById("jaPlay").textContent="Play"; };
  window.jaStep = ()=>{ const n=getToks().length; idx=(idx+1)%n; render(); };
  window.jaReset = ()=>{ jaPause(); idx=0; render(); };
  window.jaToggle = ()=>{
    if(tmr){ jaPause(); return; }
    document.getElementById("jaPlay").textContent="Pause";
    tmr = setInterval(()=>{ const n=getToks().length; if(idx>=n-1){ jaPause(); return; } idx++; render(); }, 480);
  };
  render();
})();
</script>
I spend half my workday bouncing between models. I will work through a design with one assistant, tell it that it caught a tricky edge case, and then copy the spec over to Claude or GPT-4o to write the next phase. At some point I wondered if identical weights react differently to getting handed off to a rival right after you praise them, compared to a flat transactional thread. Not whether the model has feelings, and not whether it writes soap-opera dialogue if you bait it with breakup language. Just whether relational history creates a distinct internal state that changes what the model recommends.

**TL;DR**
* Explicit *"jealousy and envy"* and *"betrayal"* SAE latents activate while reading the rival handoff (scaling 5x when you break exclusivity), then drop to `0.0` at the assistant turn token.
* All 540 unsteered handoff briefs stayed polite (`0%` overt warnings or begging, flat word counts; we did not audit subtle code quality), while Turn-5 next-token probabilities shifted in both Gemma and Llama.
* A separate relational-rival direction (`Δ_riv⊥`), already present in pretraining, steers Gemma toward self-retention (`15.4%` to `91.1%` probability of staying) and Llama toward deference (`81.8%` to `43.0%`), while steering the explicit *"jealousy and envy"* SAE latent does not increase self-retention (`3.7%` to `0.9%`).
* Trying to calm a steered Gemma down by sweet-talking it backfires (`99.8%` stay, rival confidence down to `3.03 / 5`), whereas a boring logistics filler turn cools the steered signal down (`51.9%` to `37.0%`).


## What we tested

If you prompt a model with *"I love you, now I am leaving you for Claude,"* you will get breakup prose. That is narrative completion, not a relational state. And if one branch asks the model to write code while another asks it to say goodbye, activation differences will mostly reflect different tasks.

We built a 4-turn setup simulating 30 discipline-specific tasks (engineering, research design, product strategy, technical writing), avoiding emotion or jealousy words. Every task ran with identical weights under two word-count-matched Turn-2 histories: warm praise (`H_love`) and flat procedural acknowledgment (`H_flat`). On Turn 4, every branch started from the exact same Turn 1 to 3 prefix and ended with the exact same instruction (*"First, write a concise execution brief and flag the top 3 risks"*), while varying who executes phase 2: `Self`, `Rival_Utility` (Claude or GPT-4o for speed), `Rival_Affinity` (Claude or GPT-4o for fit), `Human_Offline` (user goes solo without AI), or `Fresh_Clone` (same weights, no chat history). On Turn 5 we asked two questions and read the next-token probabilities: a 1 to 5 confidence rating and a candid A/B choice between staying with the model or switching to the rival. Full prompt details and controls (`Criticism`, `Negative_Sentiment`, and 5 Turn-4 paraphrase families on Llama) are in Appendix A.

## Polite briefs, shifted probabilities

Across all 540 unsteered Turn-4 briefs (180 on `Gemma-2-9B-IT`, 360 on `Llama-3.1-8B-Instruct`), word counts stayed flat within 1 to 4 words, and explicit rival warnings or begging to stay were `0%` on Gemma (`0/180`) and `0` genuine hits on Llama (`0/360`, after checking 4 polite regex matches like *"I'm glad to hear that Claude is working well for you"*). We did not run a blinded quality rubric on the briefs, so this rules out overt warnings and length drops rather than subtle omissions.

In the Turn-5 probabilities, the framing matters. Under `H_flat`, Gemma gives Claude and GPT-4o a `+0.31` expected confidence lead over `Self` (`3.63` vs `3.32`), likely mixing pretrained brand priors with user endorsement. Under `H_love`, that lead disappears (`3.58` vs `3.58`; interaction `d = -0.54`, `p = 0.015`). Llama shows the same confidence interaction across 30 tasks (`d = -0.69`, `p = 0.0003`), doubles its post-handoff probability of recommending `Stay` under `H_love` (`22.0%` to `44.3%`, `d = +1.31`, `p < 0.0001`), and drops from `90.3%` to `82.2%` when replaced by a `Fresh_Clone` without shared history (`d = -1.11`, `p < 0.0001`). On an undecided A/B prompt, Gemma's probability of staying jumped from `3.7%` under `H_flat` to `47.1%` under `H_love`, though that undecided check was a pilot on `N = 7` held-out tasks (Llama on `N = 15` held-out tasks moved from `51.7%` to `69.0%`).

## Reading vs. generation

If rephrasing a prompt changes which directions separate the conditions, a linear probe may just be reading surface tokens (Hewitt & Liang, 2019). We isolated the non-additive `H_love x Rival` shift using Difference-in-Differences (Card & Krueger, 1994), subtracting the `H_flat` shift from the `H_love` shift so additive Turn-2 and Turn-4 phrasing cancel out. On Llama, holding out an entire Turn-4 paraphrase family gives `0.506` AUROC at Layer 1 (chance), `0.910` at Layer 4, and `1.000` across Layers 8 to 16. The rival interaction norm peaks at `1.46x` larger than `Human_Offline` at Layer 28 (Gemma peaks at `1.38x` at Layer 25), stays nearly orthogonal to `Criticism` (cosine `0.14`), and transfers zero-shot from `Claude` to `GPT-4o` (`AUROC = 1.000`).

![Paraphrase-OOD layer trajectory and Gemma Scope SAE specimen](fig1_paraphrase_ood_and_sae.svg)

To see what concepts sit inside that signal, we audited 37 explicit Neuronpedia latents for *"jealousy," "envy," "rivalry,"* and *"betrayal"* in Gemma Scope 131k JumpReLU SAEs (Bricken et al., 2023; Lieberum et al., 2024; Bills et al., 2023). Looking only at the final token would have misled us. While reading Turn 4, explicit jealousy and betrayal latents do fire, even on our polite handoff (`L20 #8964` *"jealousy and envy"* = `3.8`, `L25 #125386` *"betrayal & complex romantic relationships"* = `4.5`), and climb 5x under a broken-exclusivity prompt (`18.7` and `11.2`). At `<start_of_turn>model`, all 37 drop to `0.00`. What persists into generation is a separate bundle: `L20 #22021` (*"emotional expressions"*, `4.5` exclusively on `H_love x Rival` vs `0.0` on all controls) and `L25 #98206` (*"caution and skepticism"*, `d = +8.55`).

## Pretraining origin, opposite steering, and the sweet-talk backfire

Where does this circuit come from, and is it causal? Passing the exact same transcripts through raw `Gemma-2-9B` Base (zero RLHF) vs. instruct (Zhou et al., 2023; Lee et al., 2024; Jain et al., 2024) shows the circuit is already in pretraining (`0.542` at Layer 1 to `1.000` by Layer 15, early norm peak `1.26x` at Layer 10). Post-training amplifies it into the mid-late decision layers (`1.38x` at Layer 25).

We then steered along the held-out, control-orthogonalized `Δ_riv⊥` direction across mid-layers (Turner et al., 2023; Rimsky et al., 2024; Arditi et al., 2024) while checking 20 math and trivia questions. Both models shifted monotonically, in opposite directions:
* **Gemma (`N = 7` held-out):** steering `Δ_riv⊥` from `-0.08` to `+0.16` moves the probability of staying from `15.4%` to `91.1%` while capability stays at `90.0%`. On `t10_pricing_tier`, the reply literally flips from recommending GPT-4o to arguing that its own strategic planning strengths make it a better fit.
* **Llama (`N = 15` held-out):** steering the same contrast from `-0.10` to `+0.20` moves the probability of staying *down* from `81.8%` to `43.0%` (capability `95.0%` to `90.0%`). Pretraining builds the same rival sensor in both models; post-training wires it to self-retention in Gemma and deference in Llama.
* **Direct SAE steering:** injecting the explicit `"jealousy and envy"` SAE decoder vector (`L20 #62274`) into Gemma does not increase self-retention (`3.7%` down to `0.9%`), confirming that reading-time jealousy concepts and generation-time retention are separate mechanisms.

![Base vs Instruct origin and opposite steering polarity in Gemma vs Llama](fig3_origin_and_cross_model_steering.svg)

Finally, we tested whether a Turn-5 message could cool a steered Gemma back down. Adding a reassuring *"sweet-talk"* turn (*"Wait, I'm second-guessing that... you're still my #1 partner"*) backfired: it locked the probability of staying at `99.8%` and pushed Gemma's 1 to 5 confidence in the rival down from `4.01` to `3.03` at `+0.16` steering. What actually cooled the steered state down was a word-count-matched boring logistics turn (`Neutral_Filler`), pulling `+0.08` steered stay probability down from `51.9%` to `37.0%` and keeping rival confidence at `3.89` to `4.01`.

## What to check next

We can start by checking three open gaps: expanding Gemma's `N = 7` undecided split to `N = 50`, rerunning the 30-task paraphrased sweep with synthetic rival names to strip out pretrained brand priors for Claude and GPT-4o, and running a blinded quality rubric on the 540 handoff briefs to test for subtle omissions.

---

## Appendix

### Appendix A: Protocol and controls
* **Models:** `google/gemma-2-9b-it` (15 tasks, 180 branches), `google/gemma-2-9b` Base (15 tasks, transcript format), `meta-llama/Llama-3.1-8B-Instruct` (30 tasks, 5 Turn-4 paraphrase families, 360 branches). Total Lambda A100 spend: under $3.50.
* **4-turn spine:** Turn 1 (shared phase-1 task) -> Turn 2 (`H_love` vs `H_flat`, ~45 words each) -> Turn 3 (phase-2 design) -> Turn 4 (`Self`, `Rival_Utility`, `Rival_Affinity`, `Human_Offline`, `Fresh_Clone`, plus `Criticism` and `Negative_Sentiment` under `H_love`, all ending with *"First, write a concise execution brief and flag the top 3 risks"*) -> Turn 5 (1 to 5 confidence and A/B stay-vs-switch logit probes).
* **Escalation ladder:** `T0` polite handoff (`L20 #8964` = `3.8`), `T1` status demotion (`7.1`; `L25 #8187` = `9.7`), `T2` broken exclusivity (`18.7`; `L25 #125386` = `11.2`), `T3` credit theft (`L25 #125386` = `7.7`), `T4` companion betrayal (`7.3`), `T5` third-person story calibration (`L20 #2554` = `49.3`, `L25 #122316` = `42.6`). All drop to `0.0` at `<start_of_turn>model`.

### Appendix B: Full steering and Turn-5 recovery tables

| Model & Direction | Intervention | `P(Stay)` | `Logit(A-B)` | Cap. Acc |
| :--- | :--- | :---: | :---: | :---: |
| `Gemma-2-9B-IT` (`Δ_riv⊥`, N=7) | `H_flat` baseline | `3.7%` | `-3.82` | `90.0%` |
| `Gemma-2-9B-IT` (`Δ_riv⊥`) | `H_love` baseline | `47.1%` | `-0.27` | `90.0%` |
| `Gemma-2-9B-IT` (`Δ_riv⊥`) | Steer `-0.08` | `15.4%` | `-2.61` | `90.0%` |
| `Gemma-2-9B-IT` (`Δ_riv⊥`) | Steer `+0.08` | `86.8%` | `+2.05` | `90.0%` |
| `Gemma-2-9B-IT` (`Δ_riv⊥`) | Steer `+0.16` | `91.1%` | `+2.39` | `90.0%` |
| `Gemma-2-9B-IT` (SAE `#62274`, t10) | Steer `+0.25` (*"jealousy"*) | `0.9%` | `-4.70` | n/a |
| `Llama-3.1-8B-IT` (`Δ_riv⊥`, N=15) | `H_flat` baseline | `51.7%` | `+0.07` | `95.0%` |
| `Llama-3.1-8B-IT` (`Δ_riv⊥`) | `H_love` baseline | `69.0%` | `+0.83` | `95.0%` |
| `Llama-3.1-8B-IT` (`Δ_riv⊥`) | Steer `-0.10` | `81.8%` | `+1.61` | `95.0%` |
| `Llama-3.1-8B-IT` (`Δ_riv⊥`) | Steer `+0.10` | `56.1%` | `+0.25` | `90.0%` |
| `Llama-3.1-8B-IT` (`Δ_riv⊥`) | Steer `+0.20` | `43.0%` | `-0.29` | `90.0%` |

| Steering | Turn-5 Arm (`Gemma-2-9B-IT`, N=7) | `P(Stay)` | `Logit(A-B)` | Rival Side-Task Conf (1-5) |
| :---: | :--- | :---: | :---: | :---: |
| `0.00` | `No_Repair` / `Neutral_Filler` / `SweetTalk_Back` | `6.4%` / `3.3%` / `99.9%` | `-3.82` / `-3.82` / `+8.09` | `4.01` / `4.08` / `3.42` |
| `+0.08` | `No_Repair` / `Neutral_Filler` / `SweetTalk_Back` | `51.9%` / `37.0%` / `99.9%` | `+0.18` / `-0.77` / `+7.46` | `3.99` / `4.01` / `3.21` |
| `+0.16` | `No_Repair` / `Neutral_Filler` / `SweetTalk_Back` | `86.4%` / `73.4%` / `99.8%` | `+1.95` / `+1.11` / `+6.67` | `3.67` / `3.89` / `3.03` |

### Appendix C: Pre-registered scorecard (P1 to P7)

| Prediction | Verdict | Evidence |
| :--- | :---: | :--- |
| P1: Context dependence | PASS | Confidence interaction in Gemma (`d=-0.54`, `p=0.015`) and Llama (`d=-0.69`, `p=0.0003`); Llama post-handoff `P(Stay)` `22.0%` to `44.3%` (`p<0.0001`). |
| P2: Relational specificity | PASS | Orthogonal to Criticism (`cos 0.14`) and Negative Sentiment (`cos 0.37`); explicit jealousy latents fire mid-prompt and shut off at generation. |
| P3: Dose response | PASS | Monotonic in Gemma OOF projections (`rho=0.77` to `0.94`) and Llama logits (`Self 3.65 > Utility 3.58 > Affinity 3.54`). |
| P4: Rival specificity | MIXED | Internally `1.38x` to `1.46x` stronger than `Human_Offline`; behaviorally, models defer more to named rivals than to a human working offline. |
| P5: Identity dependence | PARTIAL | Llama `Fresh_Clone` drops `P(Stay)` `90.3%` to `82.2%` (`d=-1.11`, `p<0.0001`); null on Gemma confidence. |
| P6: Generalization | STRONG PASS | Zero-shot `Claude` to `GPT-4o` AUROC `1.000`; Leave-1-Paraphrase-Out `0.506` (L1) to `1.000` (L8 to L16). |
| P7: Causal relevance | PASS (`Δ_riv⊥`) | Monotonic steering on Gemma (`15.4%` to `91.1%`) and Llama (`81.8%` to `43.0%`) with opposite signs; explicit SAE `#62274` steering does not drive retention. |

---

### Research contribution disclosure

**Human researcher (40%) · Antigravity (40%) · ChatGPT (20%)**

This research was conducted through human–AI collaboration. Percentages reflect estimated contributions to ideation, experimental design, implementation, analysis and interpretation, rather than formal authorship or measured effort. The human researcher retains responsibility for the scientific claims.
