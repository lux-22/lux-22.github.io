---
layout: homepage
---

## Research

<article class="research-project">
  <h3>Large-eddy simulation of low-Mach flames</h3>
  <p>A variable-density flow solver couples turbulent mixing, combustion, and heat transfer. The three cases are the UMD line burner and two NIST experiments: a methanol pool fire and a parallel panel fire.</p>
  <div class="research-fire-row">
    {% include research-figure.html asset="line-burner" width=600 height=720 title="UMD line burner" alt="Blue flame along a rectangular slot with orange flame tips that rise and fold." %}
    {% include research-figure.html asset="methanol-pool" width=568 height=720 title="NIST methanol pool fire" alt="A blue flame rises from a broad circular base into a narrow, flickering plume." %}
    {% include research-figure.html asset="parallel-panel" width=366 height=720 title="NIST parallel panel fire" alt="A tall yellow flame rises from the narrow gap between two dark vertical panels as the view rotates around them." %}
  </div>
  <ol class="research-refs">
    <li>X. Lu, C. Pantano, <a href="https://www.sciencedirect.com/science/article/abs/pii/S002199911930837X" target="_blank" rel="noopener">On mass conservation and solvability of the discretized variable-density zero-Mach Navier–Stokes equations</a>, <em>Journal of Computational Physics</em> 404 (2020) 109132.</li>
    <li>X. Lu, A discrete mass constraint for large-eddy simulation of multi-component low-Mach number reacting flows, to be submitted.</li>
  </ol>
</article>

<article class="research-project">
  <h3>Radiation modeling and neural radiation solvers</h3>
  <p>Radiation is the dominant mode of heat transfer in large fires. Predicting it requires non-gray models for the spectral absorption and emission of combustion gases and soot, and closures for turbulence–radiation and turbulence–soot interactions (TRI/TSI), which arise because radiative emission depends nonlinearly on fluctuating temperature, composition, and soot. This work assesses gas radiation models, from the weighted-sum-of-gray-gases to full-spectrum k-distribution models, in methanol pool fires, and develops a conditional source-term estimation approach to TRI in large-eddy simulations of fires that use the eddy dissipation concept.</p>
  <p>Solving the radiative transfer equation is also often the most expensive step in a fire simulation. Neural operators trained on discrete ordinates solutions can replace the radiation solver inside CFD at a fraction of the cost. In the 2D pool fire below, a trained operator reproduces the irradiation from the discrete ordinates solver (fvDOM) on a snapshot held out from training.</p>
  <div class="research-rad-row">
    {% include research-figure.html static=true asset="rad-temperature" width=600 height=444 title="Temperature" alt="Temperature field of a 2D pool fire: a hot, wavy flame near the base and cooler puffs rising above it." %}
    {% include research-figure.html static=true asset="rad-fvdom" width=532 height=444 title="Irradiation, fvDOM" alt="Irradiation field computed by the discrete ordinates solver, brightest around the hot flame region near the base." %}
    {% include research-figure.html static=true asset="rad-deeponet" width=525 height=444 title="Irradiation, DeepONet" alt="Irradiation field predicted by the neural operator, closely matching the discrete ordinates result." %}
  </div>
  <ol class="research-refs">
    <li>X. Lu, Y. Wang, <a href="https://www.sciencedirect.com/science/article/abs/pii/S1540748924000920" target="_blank" rel="noopener">Surrogate modeling for radiative heat transfer using physics-informed deep neural operator networks</a>, <em>Proceedings of the Combustion Institute</em> 40 (2024) 105282.</li>
    <li>N. Ren, X. Lu, Y. Wang, <a href="https://www.sciencedirect.com/science/article/abs/pii/S0379711225002218" target="_blank" rel="noopener">CFD modeling of radiation emission/absorption and fuel evaporation in methanol pool fires</a>, <em>Fire Safety Journal</em> (2025) 104557.</li>
    <li>X. Lu et al., <a href="https://www.sciencedirect.com/science/article/abs/pii/S0379711225002206" target="_blank" rel="noopener">A numerical study of transport phenomena and radiation transfer in compartment and facade fires</a>, <em>Fire Safety Journal</em> (2025) 104556.</li>
    <li>X. Lu, N. Ren, F. Nmira, J.-L. Consalvi, Y. Wang, <a href="https://www.sciencedirect.com/science/article/abs/pii/S1540748926000751" target="_blank" rel="noopener">A conditional source-term estimation approach for modeling turbulence–radiation interaction in eddy dissipation concept-based fire simulations</a>, <em>Proceedings of the Combustion Institute</em> 42 (2026) 106077.</li>
    <li>X. Lu, M. Daneker, L. Lu, Y. Wang, <a href="https://www.sciencedirect.com/science/article/abs/pii/S0379711225004734" target="_blank" rel="noopener">Machine learning accelerated radiative transfer modeling in CFD fire simulations</a>, <em>Fire Safety Journal</em> 163 (2026) 104819.</li>
  </ol>
</article>

<article class="research-project">
  <h3>Hydrodynamic stability of premixed flames</h3>
  <p>Thermal expansion across a premixed flame amplifies small wrinkles on the front into cusps and cells, a mechanism known as the Darrieus–Landau instability. The wrinkles add flame surface and raise the burning rate, so large flames accelerate on their own; this self-acceleration is an early step toward the fast flames and detonations that drive explosion hazards, for example in hydrogen safety. The two cases are a planar flame and an expanding flame.</p>
  <div class="research-dl-row">
    {% include research-figure.html static=true asset="dl-cusp-2d" width=698 height=874 title="Planar flame" alt="A gold flame front with a sharp upward cusp at the center; blue and red vorticity layers extend above the cusp, with streamlines bending through the front." %}
    {% include research-figure.html static=true asset="dl-expanding-2d" width=872 height=701 title="Expanding flame" alt="A circular flame front in gold with many scalloped cells and radial streaks of red and blue vorticity inside; an inset over the center magnifies two inward-pointing cusps at the top of the front." %}
    {% include research-figure.html static=true asset="dl-expanding-fronts" width=731 height=692 title="Expanding flame fronts" alt="Concentric flame fronts at equal time intervals: smooth circles near the center become scalloped cellular fronts further out." %}
  </div>
  <ol class="research-refs">
    <li>X. Lu, C. Pantano, <a href="https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/linear-stability-analysis-of-a-premixed-flame-with-transverse-shear/117E30FF6A3D485F7DB427273BD74F11" target="_blank" rel="noopener">Linear stability analysis of a premixed flame with transverse shear</a>, <em>Journal of Fluid Mechanics</em> 765 (2015) 150–166.</li>
    <li>X. Lu, M. Matalon, C. Pantano, Hydrodynamic stability of a premixed flame subject to a transverse shear: nonlinear flame development, in preparation.</li>
    <li>X. Lu, A discrete mass constraint for large-eddy simulation of multi-component low-Mach number reacting flows, to be submitted.</li>
  </ol>
</article>

<article class="research-project">
  <h3>Flame acceleration and deflagration-to-detonation transition</h3>
  <p>Deflagration-to-detonation transition (DDT) is the most severe outcome of an accidental explosion: a flame accelerates through obstacles and turbulence until a detonation forms. This work develops the chemical-diffusive model, a reduced reaction model calibrated to reproduce flame and detonation properties including the detonation cell size, and uses it to predict flame acceleration, DDT, and detonation propagation in obstructed channels and inhomogeneous hydrogen–air mixtures.</p>
  {% include research-figure.html asset="flame-acceleration" width=1100 height=283 title="Flame acceleration in an obstacle array" alt="Temperature field in a channel lined with three rows of cylinders: the hot burned region advances from left to right, the flame front wrinkling and speeding up as it passes each row of obstacles." %}
  <ol class="research-refs">
    <li>X. Lu, C.R. Kaplan, E.S. Oran, <a href="https://www.sciencedirect.com/science/article/abs/pii/S001021802100153X" target="_blank" rel="noopener">A chemical-diffusive model for simulating detonative combustion with constrained detonation cell sizes</a>, <em>Combustion and Flame</em> 230 (2021) 111417.</li>
    <li>X. Lu, C.R. Kaplan, E.S. Oran, <a href="https://www.sciencedirect.com/science/article/abs/pii/S0010218021002601" target="_blank" rel="noopener">An efficient and accurate optimization method for the chemical-diffusive model</a>, <em>Combustion and Flame</em> 232 (2021) 111517.</li>
    <li>X. Lu, C.R. Kaplan, E.S. Oran, <a href="https://www.sciencedirect.com/science/article/abs/pii/S001021802100448X" target="_blank" rel="noopener">Predictions of flame acceleration, transition to detonation, and detonation propagation using the chemical-diffusive model</a>, <em>Combustion and Flame</em> 235 (2022) 111705.</li>
    <li>X. Lu, C.R. Kaplan, E.S. Oran, <a href="https://www.sciencedirect.com/science/article/abs/pii/S154074892200308X" target="_blank" rel="noopener">Transition to detonation in inhomogeneous hydrogen–air mixtures: The importance of gradients in detonation cell size</a>, <em>Proceedings of the Combustion Institute</em> 39 (2023) 2777–2785.</li>
  </ol>
</article>

{% comment %} AMR section hidden for now; remove this comment wrapper to restore it.
<article class="research-project">
  <h3>Adaptive mesh refinement for compressible flow</h3>
  <p>The solver concentrates grid cells around sharp changes in the flow. An immersed boundary represents a thin wedge on a Cartesian grid, and a moving frame keeps a traveling shock in view.</p>
  {% include research-figure.html asset="immersed-shock-wedge" width=900 height=540 title="Immersed shock wedge" caption="Color shows density as a Mach 1.7 shock passes over a 25° wedge. Rectangles outline the refined mesh." alt="A shock sweeps across an inclined wedge as rectangular mesh patches follow the changing density field." %}
  {% include research-figure.html asset="shock-attached-frame" width=720 height=384 title="Shock-attached moving frame" caption="Temperature in a frame that travels with the leading shock, revealing the evolving cellular structure behind it." alt="The shock stays near the right edge while patterns in the temperature field evolve behind it." %}
</article>
{% endcomment %}
