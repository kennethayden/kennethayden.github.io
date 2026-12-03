---
name: Optical Engine Characterization of Methane-Hydrogen Blends
tools: [Optical Engine, Fuel Blends, Combustion Analysis, Data Processing]
image: /assets/media/hydrogen-combustion/experimental-setup.jpeg
description: Characterization of methane-hydrogen combustion using high-speed flame imaging and cylinder pressure heat-release analysis.
---

Natural gas combustion releases CO₂ along with pollutants such as NOₓ and SO₂. Hydrogen burns to water vapor alone, making it an attractive blending agent. However, mixing hydrogen with natural gas changes how the fuel actually burns. Flame speed, heat release timing, and soot formation all shift with the blend ratio, and there is a limit to how much an engine can usefully take.

This project characterized methane-hydrogen combustion in a research engine with a transparent combustion chamber that lets a high-speed camera record the flame directly as it develops. We ran fuel mixtures across a range of hydrogen fractions and air-fuel ratios, and developed routines to process the raw cylinder pressure traces and high-speed footage into the parameters that characterize engine performance. Flame color and propagation were analyzed in conjuction to connect what the combustion looked like to what the sensors measured.

The analysis identified an optimal hydrogen concentration. Efficiency and power output improve as hydrogen is added, but only up to a point. Past a certain fraction the trend reverses. Hydrogen ignites more readily than methane and begins burning ahead of it, splitting one combustion event into two poorly timed ones.

Experimental setup:  
<img alt="setup" src="/assets/media/hydrogen-combustion/experimental-setup.jpeg" class="img-fluid mb-4" style="width: 85%;" />

### Combustion Imaging
Pure methane against the best-performing hydrogen blend, recorded at 20 000 fps. The hydrogen flame is brighter and propagates fast and evenly, matching the higher heat release rate measured from the pressure traces.

<div class="row text-center mb-4">
  <div class="col-md-6 mb-3">
    <h4>Pure methane:</h4>
    <video controls muted class="w-100">
      <source src="/assets/media/hydrogen-combustion/methane-combustion.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>
  <div class="col-md-6 mb-3">
    <h4>Hydrogen content 20%:</h4>
    <video controls muted class="w-100">
      <source src="/assets/media/hydrogen-combustion/hydrogen-combustion.mp4" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>
</div>

### Data Processing
Cylinder pressure was sampled against crank angle and processed to derive the rate at which the fuel released energy through the cycle, and the total energy released by the end of it. The two graphs below show which mixture burns hardest and which extracts the most energy overall. The peak of the rate curve reveals whether that energy arrives at a useful point in the piston's travel.

<div class="row text-center mb-3">
  <div class="col-md-6 mb-3">
    <h4>Heat release rate:</h4>
    <img alt="hrr" src="/assets/media/hydrogen-combustion/HRR.png" class="img-fluid w-100" />
  </div>
  <div class="col-md-6 mb-3">
    <h4>Cumulative heat release:</h4>
    <img alt="chr" src="/assets/media/hydrogen-combustion/CHR.png" class="img-fluid w-100" />
  </div>
</div>