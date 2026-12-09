---
layout: homepage
---

## Research

<article class="research-project">
  <h3>Large-eddy simulation of low-Mach flames</h3>
  <p>A variable-density flow solver couples turbulent mixing, combustion, and heat transfer. The two benchmarks follow flames above a rectangular methane burner at the University of Maryland and a circular methanol pool.</p>
  <div class="research-fire-pair">
    {% include research-figure.html asset="line-burner" width=600 height=720 title="UMD line burner" caption="A sheet of methane flame breaks into turbulent structures above a narrow burner slot." alt="Blue flame along a rectangular slot with orange flame tips that rise and fold." %}
    {% include research-figure.html asset="methanol-pool" width=568 height=720 title="Methanol pool fire" caption="A buoyant flame narrows and flickers above a circular methanol pool." alt="A blue flame rises from a broad circular base into a narrow, flickering plume." %}
  </div>
</article>

<article class="research-project">
  <h3>Adaptive mesh refinement for compressible flow</h3>
  <p>The solver concentrates grid cells around sharp changes in the flow. An immersed boundary represents a thin wedge on a Cartesian grid, and a moving frame keeps a traveling shock in view.</p>
  {% include research-figure.html asset="immersed-shock-wedge" width=900 height=540 title="Immersed shock wedge" caption="Color shows density as a Mach 1.7 shock passes over a 25° wedge. Rectangles outline the refined mesh." alt="A shock sweeps across an inclined wedge as rectangular mesh patches follow the changing density field." %}
  {% include research-figure.html asset="shock-attached-frame" width=720 height=384 title="Shock-attached moving frame" caption="Temperature in a frame that travels with the leading shock, revealing the evolving cellular structure behind it." alt="The shock stays near the right edge while patterns in the temperature field evolve behind it." %}
</article>
