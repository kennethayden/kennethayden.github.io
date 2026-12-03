---
name: Automated Representative Volume Element (RVE) Generation and Evaluation
tools: [Microstructure Modeling, EBSD, RVE, Supercomputing, Quantitative Evaluation]
image: /assets/media/rve/rve.png
description: Automated supercomputing pipeline for generating and quantitatively evaluating synthetic 3D RVEs from EBSD scans.
---

Simulating how a metal part deforms means accounting for its internal grain structure, but simulating a full component at grain scale is computationally impossible. The standard approach is the
representative volume element: a small synthetic cube, statistically equivalent to the real material, used as the building block for larger simulations. It is what a finite element model
draws on when it needs to know how the material itself behaves. Everything downstream depends on that equivalence holding, yet checking it thoroughly is laborious enough that evaluation frequently
stops at the simpler descriptors.

This project built an automated pipeline that generates synthetic microstructures from electron backscatter diffraction scans and quantifies how representative each one is.
Statistical descriptors are extracted from the scan, passed to specialized generation software, and the resulting volume is compared back against the source data using quantitative distribution metrics.
The entire pipeline runs unattended in a supercomputing environment, generating and evaluating hundreds of candidate structures in batches.

Turning structural quality into a number made systematic optimization possible. Generation parameters could be swept and ranked on evidence instead of intuition,
which exposed both which parameters actually drive fidelity and where the underlying software hits its representational limits.

### Pipeline
<img alt="workflow" src="/assets/media/rve/pipeline.png" class="img-fluid w-100 mb-4" />

### Measured vs. Generated Microstructure
The synthetic volume is built to match the real material statistically, reproducing the distribution of grain sizes, morphology, and crystallographic texture found in the scan.

<div class="row text-center mb-4">
  <div class="col-md-6 mb-3">
    <h4>EBSD scan of 316L stainless steel:</h4>
    <img alt="ebsd-grain-map" src="/assets/media/rve/ebsd.png" class="img-fluid w-100" />
  </div>
  <div class="col-md-6 mb-3">
    <h4>Generated 316L RVE:</h4>
    <img alt="generated-rve" src="/assets/media/rve/rve.png" class="img-fluid w-100" />
  </div>
</div>

### Evaluation
The comparison below shows the texture measured from the real material against that of the generated structure, one of several properties from which a numerical error value is calculated.

Measured:  
<img alt="measured texture" src="/assets/media/rve/texture-ebsd.png" class="img-fluid w-100 mb-4" />

Generated:  
<img alt="generated texture" src="/assets/media/rve/texture-rve.png" class="img-fluid w-100 mb-3" />