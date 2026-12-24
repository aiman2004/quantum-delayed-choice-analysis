# Quantum delayed choice

Simulated photon counts for Wheeler's delayed choice experiment, analysed in Python and repeated as a two-qubit circuit in Qiskit.

![Simulated photon counts against the phase shift. Left, without the second beam splitter, both detectors stay near 1,670 counts. Right, with the second beam splitter, the counts of the two detectors rise and fall in opposite waves.](images/photon_count_data.png)

## The idea

A single photon enters a Mach-Zehnder interferometer. Whether the second beam splitter is in place is only decided after the photon has passed the first one.

- **Without the second beam splitter** (left, C = 0), both detectors count about the same number of photons at every phase shift.
- **With the second beam splitter** (right, C = 1), the two paths interfere, and the counts rise and fall with the phase shift.

## What we did

1. **Theory.** We described the interferometer with density matrices and unitary operators, then added detector efficiency, dark counts and limited visibility.
2. **Simulation.** We drew photon counts with Poisson noise for 100 phase settings.
3. **Analysis.** We fitted a cosine to the interference curve and compared the counts with an even 50/50 split, using Pearson's chi-squared test.
4. **Qiskit.** We built the same setup as a circuit with a controlled Hadamard gate and ran it on the Aer simulator, with 5,000 shots at each of 50 phase settings.

With the second beam splitter in place, the test rejects the even split (p < 0.05) at 97 of 100 phase settings in our simulation, and at 48 of 50 in the Qiskit run. The three exceptions in our simulation lie where the two curves cross.

## What it does not show

All counts are simulated, and the circuit ran on a simulator, not on quantum hardware. The simulation also does not include when the choice is made. The project shows how to analyse such an experiment. It is not experimental evidence about nature.

## Files

| File | Content |
| --- | --- |
| [Notebook](src/delayed_choice_analysis.ipynb) | Theory, simulation, analysis and all plots |
| [Slides](presentation/slides.pdf) | The presentation, with its [LaTeX source](presentation/main.tex) |
| [Images](images) | The plots as separate pictures |

## Run it yourself

```bash
pip install numpy pandas scipy matplotlib qiskit qiskit-aer notebook
jupyter notebook src/delayed_choice_analysis.ipynb
```

Run the cells from top to bottom. The notebook creates its own data.

## About

Group project by the three authors named on the first slide, for the course PHY3003, Statistics and Data Analysis in Physical Sciences, at IISER Thiruvananthapuram, 2026.
