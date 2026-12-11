---
title: "New review: ab initio methods in retrosynthesis and reaction discovery"
category: news
tags: [publications, quantum chemistry, retrosynthesis]
image: /files/retro-fig3-forward-backward.jpg
---

Can a synthesis be planned from quantum mechanics, without relying on a database of known reactions? Our review in the *International Journal of Molecular Sciences*, published on November 25, 2026, examines 919 papers to show how far the field has come.

## The question

Computer-aided synthesis planning trained on reaction databases is now a practical tool, but it can only propose chemistry that resembles what has been recorded, and it gives no mechanistic guarantee. First-principles methods offer the complement: they can propose transformations without precedent, rank them by computed free-energy barriers and justify each verified step.

## How the review was built

We selected the literature by citation snowballing from 15 seed papers, complemented by a structured Scopus search, until no new papers appeared. In total 5232 records were screened and 919 papers form the corpus. The field is organised along four axes: reaction path and network exploration, including the product-to-reactant direction; quantum-mechanical information inside synthesis planners and reactivity models; reactive machine learning potentials and generative transition-state models; and computation-guided syntheses validated by experiment.

## Key results

- **The backward direction works.** Reaction networks traced back from a product recover the known reactants of multistep name reactions, and the polyene precursors of the pericyclic cascade that leads to the methyl ester of endiandric acid C.
- **Computed networks produce new reactions that work in the laboratory,** such as the three-component synthesis of difluoroglycine derivatives.
- **Quantum-mechanical descriptors improve selectivity predictions,** especially when data are scarce or the chemistry is unlike the training set.
- **Machine learning potentials cut the cost by three to four orders of magnitude** within their training domain, with barrier errors of about 1 kcal mol⁻¹ against the DFT reference on their own benchmarks. Those errors are relative to DFT, not to experiment, and they grow for unseen chemistry.

## What has not been shown yet

No multistep route to a complex target has been planned end to end from first principles and then executed as predicted. Validated examples are single reactions or isolated key steps. Catalysis, solvent participation and conformational sampling remain the least solved parts, and machine learning components can still fail silently outside their training domain.

## What this work contributes

- A systematic, reproducible map of a literature that had grown along separate lines.
- A practical decision map that tells a synthetic chemist which method and software fit a given question.
- A roadmap towards route-level ab initio retrosynthesis, with the benchmarks that are still missing.

## Figures

<figure>
<img src="/files/retro-fig3-forward-backward.jpg" alt="Forward and backward exploration of a potential energy surface" loading="lazy">
<figcaption>Figure 3 of the review. Exploring a potential energy surface in two directions: forward, from reactants through transition states to products, and backward, from the target molecule to candidate reactants.</figcaption>
</figure>

<figure>
<img src="/files/retro-fig8-decision-map.jpg" alt="Decision map for choosing methods and software for a synthetic question" loading="lazy">
<figcaption>Figure 8 of the review. A decision map for choosing methods and software: data-driven planning when precedent exists, quantum-mechanical descriptors or transition-state calculations when selectivity or feasibility is in doubt, and backward exploration when there is no precedent.</figcaption>
</figure>

<figure>
<img src="/files/retro-fig9-roadmap.jpg" alt="Roadmap towards route-level ab initio retrosynthesis" loading="lazy">
<figcaption>Figure 9 of the review. Roadmap towards route-level ab initio retrosynthesis: data-driven search proposes routes, quantum descriptors and machine learning potentials screen the steps, backward exploration fills the gaps, and automated experiments close the loop.</figcaption>
</figure>

## Questions for discussion

- What would a fair prospective benchmark for ab initio retrosynthesis look like?
- How can a user tell that a machine learning potential has left its training domain before it gives a wrong barrier?
- For a synthetic chemist starting today, which entry point in the decision map pays off first?

## Reference

E. A. Márquez Brazón, D. Insuasty-Delgado, D. C. Carrascal-Hernández, et al. From Potential Energy Surfaces to Synthetic Routes: Ab Initio Methods in Retrosynthesis and Reaction Discovery. *International Journal of Molecular Sciences*, 2026, 27(23), 10681. [doi.org/10.3390/ijms272310681](https://doi.org/10.3390/ijms272310681)

Figures reproduced from the article under a [Creative Commons Attribution 4.0 licence](https://creativecommons.org/licenses/by/4.0/).
