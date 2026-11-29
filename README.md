# Quantum Rare-Event Estimation

How likely is a full security breach? We estimate the probability of a rare cascading failure with
amplitude amplification + maximum-likelihood amplitude estimation (MLAE), and compare it with classical Monte Carlo.
Built for the QubitGUC Hackathon (IBM Qiskit Fall Fest 2026, GUC).

## Files

| File | What it is |
|---|---|
| `Rare_Event_Estimator.ipynb` | **Main submission.** Model, oracle, diffuser, MLAE vs Monte Carlo, noise sweep, resources, benchmark. Runs with *Run All*; no account or extra files needed. |
| `Run_on_Real_Quantum_Computer.ipynb` | Runs the same circuits on IBM hardware (or the `FakeTorino` noise simulator) and analyses the saved results. Kept separate so the main notebook does not depend on an IBM account or the JSON files. |
| `hardware_run_ibm_kingston_N5.json` | Saved results of our run on the real `ibm_kingston` device (5 qubits). |
| `hardware_run_fake_torino_N4.json` | Saved results of the `FakeTorino` noise simulation (4 qubits). |
| `real_computer.ipynb` | Starter notebook from the IBM tutorial we used to learn how to submit jobs. |
| `requirements.txt` | Python packages needed. |

## Run

```
pip install -r requirements.txt
```

Open `Rare_Event_Estimator.ipynb` and choose *Run All*. For the hardware notebook, keep both JSON files in the same folder.

## AI disclosure

The interactive HTML panels at the end of the notebooks (the "Predict the measurement", "Walk through the company's
defenses" and "Run the defense scenario" sections) were generated with AI. Other AI help (debugging and syntax) is
declared on the submission form.
