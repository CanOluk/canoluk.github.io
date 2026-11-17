---
title: "Research Lines"          # was empty — set a real title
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


## 1. Visual Perception

I am interested in how the human visual system extracts information about the physical world to guide action.

My approach: Scaling principled, interpretable models to develop mechanistic understanding.
{: .approach-lead }

<figure style="max-width:720px; margin:0.75rem 0 0.25rem 0; text-align:left;">
  <img src="/images/figure.png" alt="Diagram: a visual scene is passed to an image-computable model, which produces visually guided behavior" style="display:block; width:100%; height:auto;">
</figure>  

**Mechanistic understanding**: To understand the principles of visual processing, I develop and compare image-computable models that transform images into perceptual decisions.

**Principled and interpretable models**: A principled model is optimal with respect to a well-defined objective (cost function) under explicit, well-defined task-imposed and experimenter-imposed constraints, making its assumptions and thus its strengths and weaknesses rigorously specified. An interpretable model has clearly specified computational components whose roles in achieving the overall objective are transparent.

**Scaling**: Such models are typically available only for narrowly defined, highly constrained (simple) tasks. By scaling, I mean (i) developing this class of models for relatively complex tasks that incorporate properties of natural settings, and (ii) designing models that generalize across variations of the same task. 

<!-- Collapsible “The advantages” section -->
<details class="drop" name="research-accordion" markdown="1">
  <summary class="h3-toggle">The advantages</summary>

  <!-- Keep an H3 for TOC/anchors but hide it visually -->
  <h3 id="advantages" class="sr-only">The advantages</h3>

  1. Posing novel questions about mechanisms of visual processing (e.g. Oluk et al., 2023)
  2. Allows us to explore the model space rigorously by thinking about the constraints and biologically plausible approximations (e.g. Oluk & Geisler, 2024)
  3. Provides a benchmark to compare human and model performance, helpful for ML models where benchmarks are unavailable (e.g. Oluk & Geisler, 2025)
  4. Applicable to a broad range of problems (e.g. 3D perception, motion perception, target identification)
</details>

<!-- Collapsible “Examples” -->
<details class="drop" name="research-accordion" markdown="1">
  <summary class="h3-toggle">Examples</summary>

  <!-- keep an H3 for TOC/anchors but hide it visually -->
  <h3 id="examples" class="sr-only">Examples</h3>

  **1. Target identification under high levels of uncertainty**
  {: .example-title}
 **Oluk, C.** and Geisler, W. S. (2025). Evaluating ideal observers for large target identification tasks
under additive white noise. *47th European Conference on Visual Perception*, Mainz, Germany. [Poster](/files/ECVP_2025.pdf)

  [**Oluk, C.**, & Geisler, W. S. (2025)](https://jov.arvojournals.org/article.aspx?articleid=2802525). Target identification under high levels of amplitude, size, orientation and background uncertainty. *Journal of Vision*, 25(2), 3. [GitHub Page.](https://github.com/CanOluk/Target_Identification)

  [**Oluk, C.**, & Geisler, W. S. (2023)](https://jov.arvojournals.org/article.aspx?articleid=2792955). Effects of Target-Amplitude and Background-Contrast Uncertainty Predicted by a Normalized Template-Matching Observer. *Journal of Vision*, 23(12), 8. [GitHub Page.](https://github.com/CanOluk/Amplitude_Contrast_Uncertainty)

  **2. Perception of 3D orientation and depth of a planar surface**
  {: .example-title}
  [**Oluk, C.**, Bonnen, K., Burge, J., Cormack, L. K., & Geisler, W. S. (2022)](https://jov.arvojournals.org/article.aspx?articleid=2778771). Stereo slant discrimination of planar 3D surfaces: Frontoparallel versus planar matching. *Journal of Vision*, 22(5), 6. [GitHub Page.](https://github.com/CanOluk/Stereo-Slant-Discrimination)  

  [**Oluk, C.**, & Geisler, W. S. (2020)](https://jov.arvojournals.org/article.aspx?articleid=2771656). Ideal observers for the estimation of disparity in random-pixel stereograms. *Vision Sciences Society Meeting*, virtual. Abstract in *Journal of Vision*, 20(11), 578. [GitHub Page.](https://github.com/CanOluk/OptimalDisparityEstimation)

  **3. Perception of the global motion direction (ongoing)**
  {: .example-title}
  [**Oluk, C.**, Szinte, M., Masson, G. S., & Mamassian, P. (2026)](https://doi.org/10.64898/2026.11.12.766172). Confidence in global motion discrimination is better predicted by perceptual reliability than by stimulus-based heuristics. *bioRxiv*.

  **Oluk, C.**, Szinte, M., Masson, G. S., Mamassian, P. (2024). Confidence responses in global motion discrimination task     are well predicted by visual reliability. *Vision Sciences Society Meeting*, Florida, US. [Poster](/files/VSS_2024.pdf)

  **4. Perception of the direction and magnitude of the vernier presented in a motion stream (ongoing)**
  {: .example-title}
  Holdsworth, M., Menétrey, M. Q., **Oluk, C.**, and Herzog, M. H. (2025). A continuous adjustment task allows for better      understanding of visual feature integration in a Sequential Metacontrast Paradigm. *47th European Conference on Visual       Perception*, Mainz, Germany.
</details>




## 2. Beyond Visual Perception

I am also broadly interested in human behavior and its underlying neural mechanisms. My approach can be easily extended to tasks where there are non-visual mechanisms (e.g. confidence, awareness) also leading the behavior in addition to perceptual mechanisms.

<!-- Collapsible “Examples” -->
<details class="drop" name="research-accordion" markdown="1">
  <summary class="h3-toggle">Examples</summary>

  <!-- keep a real H3 for TOC/anchors but hide it visually -->
  <h3 id="examples-2" class="sr-only">Examples</h3>

  **1. Confidence in perception of the global motion direction (ongoing)**
  {: .example-title}
  [**Oluk, C.**, Szinte, M., Masson, G. S., & Mamassian, P. (2026)](https://doi.org/10.64898/2026.11.12.766172). Confidence in global motion discrimination is better predicted by perceptual reliability than by stimulus-based heuristics. *bioRxiv*.

  **Oluk, C.**, Szinte, M., Masson, G. S., Mamassian, P. (2024). Confidence responses in global motion discrimination task     are well predicted by visual reliability. *Vision Sciences Society Meeting*, Florida, US. [Poster](/files/VSS_2024.pdf)

  **2. Awareness of the perception of the vernier presented in a motion stream (ongoing)**
  {: .example-title}
  Holdsworth, M., Menétrey, M. Q., **Oluk, C.**, and Herzog, M. H. (2025). A continuous adjustment task allows for better      understanding of visual feature integration in a Sequential Metacontrast Paradigm. *47th European Conference on Visual       Perception*, Mainz, Germany.
</details>


## 3. Theory for model selection

The theoretical model space for each task is vast. With recent advances in machine learning and computational resources, it is now far easier to develop mechanistic models, which makes the practical model space large. Thus, we rely on secondary principles such as simplicity, normative criteria, and assumptions about model type to identify models that are more likely to be human-like. I am interested in formalizing these model selection and development procedures, emphasizing generalizability and scalability as prerequisites.

<!-- Collapsible “Examples” -->
<details class="drop" name="research-accordion" markdown="1">
  <summary class="h3-toggle">Examples</summary>

  <!-- keep an H3 for TOC/anchors but hide it visually -->
  <h3 id="examples-3" class="sr-only">Examples</h3>

  **1. Efficiency as a model selection criterion (ongoing)**
  {: .example-title}
</details>

