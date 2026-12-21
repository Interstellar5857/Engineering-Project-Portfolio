**<ins>Injector Orifice Design:</ins>**

**Objective**

The objective of this project was to create a layout of injector orifices on the pintle injector for Havoc 2, TREL’s most capable pressure-fed engine. The chosen layout would have to be optimized to yield the greatest mixing efficiency within droplets and the smallest atomized droplets of propellant possible, improving combustion efficiency by ensuring that the local mixture ratio within the droplets closely matches the global mixture ratio and by reducing the energy needed to vaporize propellants after impingement.

**Contribution**

I was tasked with owning the injector orifice layout as well as the sizing for the RP annulus (orifices on the pintle ejected LOX), while other team members worked on designing internal flow channels within the injector pintle/ plate, CFD simulations, and bolt modeling. Part of my responsibilities was to ensure that the pintle would survive combustion loads with this new orifice configuration (FEA).

**Engineering Process/ Design Decisions**

I went about designing the orifice configuration by first identifying target assumptions that would let me define the geometry of the orifices. I estimated the density of RP-1 to be approximately 800 kg/m^3 and LOx to be 1141 kg/m^3 (at its boiling point). The LOx and RP mass flow rates were known based on the engine setpoints, and a set percentage of the LOx mdot was intended to be used for cooling the pintle’s tip by creating an LOx-rich mixing zone. Another important factor is the discharge coefficient of the annulus and the orifices → this was assumed to be 0.7 for both, based on reading I did with the Rocket Propulsion Elements textbook as well as NASA’s SP-8089 paper on L/D relations (sources I found through research). An important metric for injectors, I found, was the total momentum ratio (TMR), defined as the ratio of LOx momentum to RP momentum in my case. Although many papers studied TMRs close to 1 for favorable mixing characteristics, a different TMR was chosen for the pintle based on the recommendations of Tom Mueller, who suggested the value in a design review conducted several years prior with TREL. The LOx stiffness target was also taken from the review.

My methodology for finding allowable orifice areas and sizing the RP annulus came from using the TMR, continuity, and incompressible flow equations. The formulation is listed below:

```math
\mathrm{TMR}
=
\frac{\dot{m}_{\mathrm{LOX}}V_{\mathrm{LOX}}}
{\dot{m}_{\mathrm{RP}}V_{\mathrm{RP}}}
```

```math
V_{\mathrm{LOX}}
=
\frac{\mathrm{TMR}\,\dot{m}_{\mathrm{RP}}V_{\mathrm{RP}}}
{\dot{m}_{\mathrm{LOX}}}
=
\frac{\mathrm{TMR}\,\dot{m}_{\mathrm{RP}}^{2}}
{\dot{m}_{\mathrm{LOX}}\rho_{\mathrm{RP}}A_{\mathrm{RP}}}
```

```math
\dot{m}_{\mathrm{LOX}}
=
\rho_{\mathrm{LOX}}A_{\mathrm{LOX}}V_{\mathrm{LOX}}
```

```math
A_{\mathrm{LOX}}
=
\frac{\dot{m}_{\mathrm{LOX}}}
{\rho_{\mathrm{LOX}}V_{\mathrm{LOX}}}
=
\frac{\dot{m}_{\mathrm{LOX}}^{2}\rho_{\mathrm{RP}}A_{\mathrm{RP}}}
{\mathrm{TMR}\,\rho_{\mathrm{LOX}}\dot{m}_{\mathrm{RP}}^{2}}
```

```math
\dot{m}
=
C_d A\sqrt{2\rho\Delta P}
```

```math
\dot{m}_{\mathrm{LOX}}
=
C_d
\frac{\dot{m}_{\mathrm{LOX}}^{2}\rho_{\mathrm{RP}}A_{\mathrm{RP}}}
{\mathrm{TMR}\,\rho_{\mathrm{LOX}}\dot{m}_{\mathrm{RP}}^{2}}
\sqrt{2\rho_{\mathrm{LOX}}\Delta P}
```

```math
1
=
\frac{
C_d\,\mathrm{MR}\,\rho_{\mathrm{RP}}A_{\mathrm{RP}}
\sqrt{2\rho_{\mathrm{LOX}}\Delta P}
}{
\mathrm{TMR}\,\rho_{\mathrm{LOX}}\dot{m}_{\mathrm{RP}}
}
```

```math
C_d
=
\frac{\mathrm{TMR}}{\sqrt{2}}
\frac{
\sqrt{\rho_{\mathrm{LOX}}}\,\dot{m}_{\mathrm{RP}}
}{
\mathrm{MR}\,\rho_{\mathrm{RP}}A_{\mathrm{RP}}\sqrt{\Delta P}
}
```

The equations allowed me to map the RP annulus area as a parameter for the Cd of the LOX orifices, and I wrote a python script that swept through RP annulus outer diameters until a nominal value was found to achieve a LOX orifice Cd of 0.7. The incompressible flow equations were then used to find RP stiffnesses. Initially, based on my lead’s feedback, I accounted for an assumed blockage factor of 0.7 and equal areas on our double-row orifice design, which yielded an orifice count and orifice dimensions (given by geometry).

After going through a PDR with these findings, I learned that the analysis I did with blockage factor and the double-slit design was not grounded in existing research. I needed to be much more specific about how I got some of the values to make the design more credible.

To address this action item, I looked through over a dozen research papers that evaluated blockage, height to width ratios, etc. to obtain findings that were the most relevant for our goals. Two papers stood out - one paper related the local momentum ratio (LMR) and height to width ratios of the orifices to droplet size, while the other evaluated slit area ratios and blockage factor to both mixing efficiency and droplet size. As the latter’s experimental setup was more similar to a typical double-row pintle and both performance criteria were addressed, I chose its findings to continue the analysis. I found that a slit area ratio of 0.2 was an optimum for the lowest droplet diameter and a high mixing efficiency, but the blockage factor findings remained ambiguous.

Performance parameter optimization papers (Xie et al., Kim et al.):

<img src="images/injector-orifice-design-01.png" alt="injector orifice design — image 1" width="292">

<img src="images/injector-orifice-design-02.png" alt="injector orifice design — image 2" width="357">

The CFD conducted by my team members also revealed some problems with the current design: only 80% of the orifice channels were being used by the free stream; a thick boundary layer had formed near the bottom of the primary layer. Based on research for improving the discharge coefficient of orifices, I found a paper by Chu-Lang Yeh in the Oxford Journal of Mechanics that stated that a 25 degree (half-angle) chamfer produced the highest discharge coefficient from a numerical analysis study, and I implemented this chamfer on the inner wall of the pintle as a result. This new design produced a measurable improvement over the old design, as seen in the CFDs below:

<img src="images/injector-orifice-design-03.png" alt="injector orifice design — image 3" width="371">

With the finalized orifice design, I chose to verify the pintle’s structural integrity using Ansys Static Structural. I treated the pintle base as a fixed support, and applied a thermal load of 300°C (upper bound; O-ring seal melting temperature) and an internal pressure load of 575 psi (15% stiffness, uniform pressure to be conservative in analysis).

<img src="images/injector-orifice-design-04.png" alt="injector orifice design — image 4" width="486">

<img src="images/injector-orifice-design-05.png" alt="injector orifice design — image 5" width="351">

**Results**

Based on the design decisions made, this was the updated CAD cutaway for the pintle:

<img src="images/injector-orifice-design-06.png" alt="injector orifice design — image 6" width="278">

The pintle will be printed in the next few weeks if we win the Freeform metal 3D printing design competition.

**Lessons Learned and Next Steps**

One of the main things I learned from this project was that even small design decisions made for engineering hardware (propulsion specifically) must be meticulously analyzed over relevant metrics before they are implemented; any changes can result in substantial changes to system performance. After a second injector PDR, one of the main notes for my project was that we needed to do further analysis beyond the placeholder blockage factor of 0.7 and the slit area ratio of 0.2 from the Kim et al. paper. Our next steps with the Havoc-2 injector project are to print pintles with varying blockage factors and slit area ratios to generate our own experimental results; we are currently developing a plan to get numerous pintles printed and tested with water/ ethanol simulant coldflows to gauge the mixing efficiency within droplets and atomization of various configurations.
