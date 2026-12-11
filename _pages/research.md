---
title: "Research"
permalink: /research/
layout: single_full
toc: true
toc_sticky: true
hide_title: false           # <— hide the H1 on this page
toc_label: false           # <— hide the “On this page” heading in the TOC
tight_top: true        # <— NEW: enable tighter top spacing for this page only 
page_css:
  - /assets/css/research.css
---

I study how the human visual system extracts information about the physical world to guide behavior. I build image-computable models, which take the image itself as input, and compare them with human performance in psychophysical experiments.
{: .research-lead }

## Approach

Much of what we know about perception comes from simple laboratory tasks with well-controlled stimuli. I start from such tasks and take them, step by step, closer to natural conditions. A task can move on two sides. On the **encoding** (input) side, the stimuli become more natural and more variable. On the **decoding** (output) side, the responses become richer, from binary choices to continuous reports.

<figure class="research-figure research-figure--map">
  <img src="/images/scaling_map.svg" alt="Map of my projects on two axes, encoding (input) and decoding (output). Simple laboratory tasks are at the lower left and natural tasks at the upper right. Four projects are marked with numbers, and an ellipse marks the current work on normalization in space and time.">
  <figcaption>The numbers refer to the projects below. The ellipse marks my current work.</figcaption>
</figure>

The models include Bayesian ideal observers, models of neural populations, and machine-learning models trained on the same tasks.

## Projects

<div class="projects" markdown="1">

<div class="project" markdown="1">

### Detection under uncertainty

With Wilson Geisler, UT Austin
{: .project__with }

We measured detection and identification while the amplitude, size, and orientation of the target and the contrast of the background varied from trial to trial. A template-matching observer with divisive normalization performs close to the ideal observer and accounts for the main patterns in human performance.

[Oluk & Geisler (2025)](https://doi.org/10.1167/jov.25.2.3) [Code](https://github.com/CanOluk/Target_Identification) [Oluk & Geisler (2023)](https://doi.org/10.1167/jov.23.12.8) [Code](https://github.com/CanOluk/Amplitude_Contrast_Uncertainty)
{: .project__links .link-pills }

</div>

<div class="project" markdown="1">

### 3D slant from stereo

With Wilson Geisler and colleagues, UT Austin
{: .project__with }

A slanted surface projects differently to the two eyes. We compared human slant discrimination with two model observers, one based on the standard frontoparallel matching and one on planar matching, which takes the slant into account. Both capture the pattern of human thresholds, and planar matching is the more precise of the two.

[Oluk et al. (2022)](https://doi.org/10.1167/jov.22.5.6) [Code](https://github.com/CanOluk/Stereo-Slant-Discrimination)
{: .project__links .link-pills }

</div>

<div class="project" markdown="1">

### Motion direction and confidence

With Pascal Mamassian and colleagues, ENS Paris
{: .project__with }

Observers reported one of eight directions of global motion and then chose the more confident of two such decisions. Confidence was better predicted by the reliability of the perceptual representation than by heuristics based on the stimulus.

[Oluk et al. (2026), bioRxiv](https://doi.org/10.64898/2026.11.12.766172) [Poster](/files/VSS_2024.pdf)
{: .project__links .link-pills }

</div>

<div class="project" markdown="1">

### Temporal integration

With Michael Herzog, EPFL
{: .project__with }

How are features that arrive at different times combined into one percept? I studied this with small spatial offsets in a moving stream of lines and with continuous reports. Our book chapter reviews the related question of whether conscious perception is discrete or continuous.

[Oluk & Herzog (2026), book chapter](https://doi.org/10.1016/B978-0-443-29258-3.00021-5)
{: .project__links .link-pills }

</div>

</div>

## Current work

With [Rachel Denison](https://sites.bu.edu/denisonlab/) at Boston University, I work on divisive normalization. It is well established in space, and we study how it operates in time and how the two interact.
