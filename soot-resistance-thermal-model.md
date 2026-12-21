**<ins>Soot Resistance & Thermal Model:</ins>**

**Objective**

The objective of this project was to create a python script that calculates the thermal resistance of the soot layer within our kerolox Havoc-1 engine by anchoring a constant resistance model with existing hotfire data,

**Contribution**

My contribution to the project was researching heat transfer equations and using them to create a 1-directional heat flow model of the whole combustion chamber, including the deposited soot layer on the inner wall. Other team members were using a competing empirical model from NASA to try and gauge soot resistance as well.

**Engineering Process**

I was assigned this problem during my first week on the team, with limited prior knowledge of rocket engine heat transfer. I began by independently researching heat transfer equations (bartz correlation, etc.) through Huzel & Huang’s liquid rocket engine design textbook and other NASA publications. Based on this research, I adopted several simplifying assumptions, including one-dimensional heat transfer through the chamber wall, negligible heat loss to the surroundings by radiation, and a constant effective soot resistance.

The available hotfire temperature measurements were the RP-1 coolant temperatures at the upper and lower regenerative cooling manifolds. My approach was to use these measurements to estimate an effective soot resistance by matching the model’s predicted coolant temperature rise to the test data. To do so, I developed a Python solver that represented the chamber geometry with a cubic spline function and calculated geometric quantities such as local area ratios. Using this geometry and the relevant fluid and wall material properties, the model calculated gas-side wall temperatures, coolant-side wall temperatures, and the coolant temperature profile along the engine iteratively.

A significant challenge was the coupling between these different temperature regimes: changing the assumed soot resistance affected the wall temperatures and heat transferred to the coolant. For each trial resistance, the solver calculated the temperature profiles and compared the predicted upper-manifold coolant temperature with the measured value. It then adjusted the resistance until the prediction matched the test data.

Predicted temperature profile across the engine in K (from combustion chamber exit to injector plate), including soot resistance:

<img src="images/soot-resistance-thermal-model-01.png" alt="soot resistance thermal model — image 1" width="484">

**Results**

The solver produced a fitted soot resistance value that matched the measured upper-manifold coolant temperature. However, this value was lower than the estimate obtained by my other teammates using their NASA empirical model. The discrepancy remained unresolved, so I could not treat the fitted value as a validated measurement of soot resistance. During the analysis, I also observed that relatively small changes in assumed soot resistance produced substantial changes in predicted wall temperatures, which was used as evidence to validate the notion that soot can have significant thermal effects even as a thin coating on the copper walls. In the end, these efforts highlighted the importance of evaluating the model’s assumptions before using its results to inform engine operating limits; both the empirical model and the constant soot model use assumptions, and the findings of the NASA model still have to be validated by anchoring with new test data.

**Next Steps and Lessons Learned**

This project taught me that matching experimental data does not necessarily establish that a model accurately represents the underlying physics. With only two coolant temperature measurements, I had limited evidence to distinguish the effect of soot resistance from other modeling assumptions. I also gained experience translating heat transfer equations into an iterative Python solver and independently learning unfamiliar engineering concepts related to propulsion. Investigating the difference between the fitted and empirical resistance estimates would be an important next step, alongside evaluating the model’s sensitivity to its assumptions and identifying additional measurements that could support validation. Our current selection of sensors on the engine is limited, so another possible next step is expanding the amount of sensors located on the Havoc engines.
