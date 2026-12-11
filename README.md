 # SIMULATION-OF-AN-ETCH-PROFILE-IN-A-SILICON-SUBSTRATE-USING-SEMULATOR-3D
EXPERIMENT NO. 4 SIMULATION OF AN ETCH PROFILE IN A SILICON SUBSTRATE USING SEMULATOR 3D

## Aim
To create a masked etch process on a virtual silicon substrate using SEMulator 3D and study how etch depth and lateral-to-vertical etching behaviour influence the resulting profile.

## Learning outcomes
•	Explain the purpose of a mask in silicon etching.

•	Construct a basic mask-and-etch process sequence.

•	Inspect the etched structure in 3D and cross-section views.

•	Relate etch depth and lateral etching to the shape of the simulated profile.

## Software requirements
•	SEMulator 3D installed and licensed.

•	Instructor-provided silicon wafer and simple mask/layout template.

•	Etch process primitive and mask/lithography functions supported by the installed version.

•	3D viewer and measurement tools, if enabled in the licence.

## Theory
Etching removes selected material from a substrate to transfer a pattern or form a three-dimensional feature. In a typical masked process, a patterned masking layer protects selected regions while exposed silicon is etched. Wet anisotropic etching, such as KOH etching of single-crystal silicon, depends strongly on crystal orientation and can produce crystallographic sidewalls. Dry etching can be directional or isotropic depending on the process conditions.
In SEMulator 3D, an etch process is represented by parameters such as etch depth, material selectivity and lateral-to-vertical etch behaviour, depending on the process model. A low lateral-to-vertical ratio represents a more directional profile; a larger ratio represents more lateral removal. This simplified virtual exercise studies geometry and process integration. It does not calculate KOH reaction chemistry, crystallographic etch rates or electrochemical effects unless a specifically calibrated model is available.

## Suggested simulation task
Create a simple opening in a masking layer over silicon and etch the exposed silicon. Keep the mask geometry and all other settings constant while varying the etch depth. If the installed model supports lateral etching, compare a more directional case with a more isotropic case.
<img width="840" height="117" alt="image" src="https://github.com/user-attachments/assets/1840a01a-4369-4010-b22e-ec722eb3fb53" />

## Simulation workflow
1.	Open the instructor-provided silicon wafer project or create a new wafer model.

2.	Create or load a simple layout containing one rectangular opening in a masking layer. Use the same opening dimensions for all runs.

3.	Add the required masking/deposition and pattern-transfer steps supported by the software template. Verify that the mask protects the intended regions.

4.	Add an etch process step. Select silicon as the target material and configure the nominal etch depth and lateral behaviour using the available process parameters.

5.	Save and build Run A. Open the resulting 3D model and inspect the etched opening from the top and in cross-section.

6.	Measure the etched depth and, if available, the opening width at the top and bottom of the profile.

7.	Repeat for Runs B and C, changing only the parameter specified in the comparison table.

8.	Compare the resulting profiles and note whether the sidewalls are relatively vertical, sloped or laterally undercut.

9.	Capture screenshots of the mask/layout, process-step settings and final cross-sections.

## Observation table
<img width="836" height="245" alt="image" src="https://github.com/user-attachments/assets/b173857a-6fdb-4b52-be6d-05f51aaa1140" />

## Analysis
Discuss the effect of increasing etch depth on the feature geometry. For the lateral-etch comparison, explain how lateral material removal changes the sidewall shape and feature dimensions. If the software does not expose a lateral-etch parameter in the selected model, perform only the depth comparison and mark the lateral comparison as 'Not supported by selected template'.

## Output to be attached
<img width="475" height="206" alt="image" src="https://github.com/user-attachments/assets/dc27f0f4-c8a2-4c47-ab0f-51e400c8b2e3" />

## Result
A masked silicon etch process was simulated in SEMulator 3D. The 3D and cross-sectional profiles were inspected, and the influence of the selected etch parameters was documented.

 
