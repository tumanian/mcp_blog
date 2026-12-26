---
title: "Steering leakage: what can we learn about a model from its code?"
date: 2026-12-24T00:00:00-08:00
tags: ["ai", "interpretability"]
description: "What survives when an internal model perturbation becomes text, and what can a second model actually recover?"
draft: false
cover:
  image: "slide-1.png"
  relative: true
  alt: "Experimental setup for within-family and cross-family steering detection"
---

**TL;DR:**

- Steering towards an emotion-related activation direction (similar to Anthropic's work on emotion concepts) leaves subtle statistical signatures that aren't obvious on casual inspection but are recoverable by a trained classifier with near-perfect AUROC in some settings when aggregating 20 samples. [Explore the rollouts here](/steering_explorer/).
- This holds even when the outputs are restricted to code blocks with no explicit emotion-lexicon hits: for example, a classifier trained on Llama's coding rollouts can distinguish different emotion-steering conditions. Code blocks can still include comments and docstrings.
- In some cases, broader emotional distinctions can be recovered even by a classifier trained on rollouts from a different model family (e.g. training on Qwen signatures and testing on Llama). The clearest cross-family result is arousal-like discrimination rather than fine-grained emotion or valence identification.
- More broadly, a zero-shot LLM reader can sometimes detect perturbation, including random steering, just from reading code without emotionally charged vocabulary, but generally cannot reliably differentiate valence or specific emotions. One possible explanation is that the perturbation creates unusual token-distribution patterns.
- This could be useful for black-box monitoring of reward hacking or deception, particularly as chain-of-thought becomes less observable, if those behaviors induce detectable internal changes that leave traces in other output tokens. This is a hypothesis to test, not something established by the current experiments.

Over the past few weeks I've been looking at a question that's been on my mind: if I steer a model towards an emotion, does any information about that intervention survive when I ask it to do something completely unrelated, like write code?

An obvious answer is that any perturbation will change the output distribution. The more interesting question is whether the change is specific to the steering direction, whether it transfers across model families, and what another model can actually recover about it.

## The setup

I generate rollouts from Llama, Qwen and Mistral using activation directions associated with fear, calm, desperation and happiness. I also generate unsteered rollouts and use KL-matched random directions as controls. I extract closed-fence code blocks (L2), which can still contain comments and docstrings, and train detectors on one set of prompts before evaluating on held-out prompts, both within and across model families. In the stricter evaluations I exclude samples with explicit emotion-lexicon hits.

The [interactive slides](/steering_slides/) show the original experimental setup and earlier results. The [follow-up slides](/activation_steering_continuation/) cover the subsequent experiments, including the downstream MLP interventions.

## 1. A lot of the signal is in the bag of words

One of the questions was whether ModernBERT is picking up on complex structural properties of the code. It turns out that TF-IDF often gets surprisingly close. Detection also largely survives post-tokenization shuffling, and even simple character-level and formatting features retain predictive power.

Some of the predictive features are quite mundane: imports, indentation, punctuation and ordinary lexical preferences. None of those individually says much about an emotion, but aggregated across multiple generations they can be informative.

<div style="margin:1.5rem 0">
<iframe src="/steering_slides/#3" title="Held-out code sample comparison from the steering leakage slides" loading="lazy" style="display:block;width:100%;aspect-ratio:16/10;border:1px solid var(--border);border-radius:8px"></iframe>
<small><a href="/steering_slides/#3">Open the original slide and code samples in full size</a>.</small>
</div>

## 2. What information can we actually recover?

The following is the supervised decoding ladder on L2, with emotion vocabulary masked.

| ModernBERT task | Llama → Llama | Qwen → Qwen | Llama → Qwen | Qwen → Llama |
|---|---:|---:|---:|---:|
| Steered vs. unsteered | 0.930 | 0.966 | 0.736 | 0.853 |
| Emotion vs. random | 0.993 | 0.980 | 0.970 | 0.890 |
| Aroused vs. calm | 0.945 | 0.851 | 0.793 | 0.646 |
| Four-way emotion (OvR) | 0.836 | 0.821 | 0.565 | 0.556 |

*AUROC at k=20, i.e. pooling scores over 20 samples. Four-way results use one-vs-rest AUROC, not classification accuracy. Arousal here is an operational grouping of three emotion directions versus calm, not a measured internal state.*

The biggest takeaway for me is that the classifiers can distinguish emotion steering from random steering, even across Llama and Qwen. They can also recover more fine-grained direction-specific information within a family. This becomes much harder across families, suggesting that broader statistical distinctions transfer more readily than individual emotion identity.

Random directions are surprisingly variable. Some produce very strong signatures on the emotion-trained detectors, and others produce the opposite. A single random direction is not a particularly reliable negative control.

<div style="margin:1.5rem 0">
<iframe src="/steering_slides/#2" title="Earlier cross-family L2 classification results" loading="lazy" style="display:block;width:100%;aspect-ratio:16/10;border:1px solid var(--border);border-radius:8px"></iframe>
<small><a href="/steering_slides/#2">Open the original results breakdown</a>. This slide predates the decoding ladder above.</small>
</div>

## 3. Where does the signal come from?

I also looked at the generation side using logit attribution and matched activation replacement. Replacing broad stretches of the downstream MLP stack substantially reduces detection, whereas replacing the highest-attribution neurons alone doesn't eliminate it. So far, the evidence points to distributed MLP mediation rather than a small leakage circuit.

Interestingly, replacing the final three MLPs in Llama sometimes increases detectability. My initial thought was that this might rhyme with endogenous steering resistance, but the follow-up doesn't show a corresponding improvement in emotion specificity. It could be a generic stylistic effect of the replacement itself.

## 4. What about zero-shot?

I was initially quite excited that one LLM could sometimes detect steering in another model's code without any labeled examples. However, my original judge prompt was leading: I explicitly told it to look at tone, urgency and style. I switched to an open-ended emotion readout without supplying candidate emotion labels.

The result is considerably less strong. Most L2 zero-shot readers appear to recognize a generic perturbation signature, not the original emotion. Random steering can produce similar shifts. Qwen → Llama shows a hint of semantic specificity under one evaluation, but the effect is sensitive to prompt format and statistical treatment, so I'm treating it as exploratory.

<div style="margin:1.5rem 0">
<iframe src="/steering_slides/#4" title="Original zero-shot Yes/No judge results" loading="lazy" style="display:block;width:100%;aspect-ratio:16/10;border:1px solid var(--border);border-radius:8px"></iframe>
<small><a href="/steering_slides/#4">Open the original zero-shot judge results</a>. These use the guided Yes/No prompt, not the later open-ended readout.</small>
</div>

The interesting distinction here is that information can be learnable by a dedicated classifier without being readily recognizable by another LLM.

## Why might this be useful?

I'm curious about black-box monitoring. If induced changes leave statistical traces in otherwise unrelated technical outputs, we might be able to use neutral tasks as an additional monitoring channel when we don't have access to the activations.

There is also a caution: a monitor that gets high AUROC on a particular induced state might be detecting generic perturbation rather than the state it claims to recognize. Multiple unrelated controls and explicit specificity tests seem quite important.

I'd love to test this on data for more safety-relevant behaviors, such as deception or reward hacking. So far these experiments concern artificial steering, not naturally occurring misalignment. I'm currently auditing the results and consolidating the experiments into a longer write-up. If you have a dataset that might lend itself to this approach, I'd love to hear from you.
