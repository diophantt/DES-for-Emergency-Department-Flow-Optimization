Discrete Event Simulation for Emergency Department Flow Optimization

A fully‑featured Discrete Event Simulation (DES) built using SimPy to model patient flow through a hospital Emergency Department (ED). This simulation captures triage, clerical processing, consultations, diagnostics, bed usage, nursing care, and discharge all driven by realistic stochastic processes and resource constraints.
The model supports multiple scenarios, including staffing interventions and a Fast Track system for low‑acuity patients.


PROJECT OVERVIEW

This project simulates the operational behavior of an Emergency Department over a 30‑day period (43,200 minutes), including:
Dynamic patient arrivals based on time‑of‑day
Triage levels (1–5) with configurable probabilities
Resource‑constrained processes (nurses, doctors, clerks, beds, x‑ray, lab)
Optional Fast Track pathway for low‑acuity patients
Multiple intervention scenarios
Replication‑based performance evaluation
Automatic visualization generation

The goal is to evaluate how operational changes affect:
Waiting times
Length of stay (LOS)
Queue lengths
Resource utilization
System bottlenecks


KEY FEATURES

Discrete‑event simulation engine using SimPy
Time‑dependent arrival rates (day vs night)
Triage‑based routing with Fast Track logic

Resource modeling for:
 Triage nurses
 Clerks
 Doctors
 Nurses
 X‑ray machines
 Lab
 Beds

Scenario testing:
 
 Baseline
 Intervention 1 (extra doctor)
 Intervention 2 (Fast Track)

Performance metrics:
 
 Consultation wait time
 
 Total length of stay
 
 Queue lengths
 
 Doctor & bed utilization

Visualization:
 
 LOS histogram
 
 Queue length time series
 
 Doctor utilization time series
 
 LOS boxplot across scenarios


SYSTEM FLOW 

1. Patient Arrival

Arrival rate depends on hour of day
  
Triage level randomly assigned (levels 1–5)

2. Triage

Handled by triage_nurses

Duration: triangular distribution (2, 5, 8)

3. Clerical Processing

Handled by clerks

Duration: exponential (mean 4 minutes)

4. Consultation

Two pathways:

Fast Track (if enabled)

For triage levels 4–5

Handled by fast_track_nurse

Duration: triangular (5, 10, 15)

Standard Consultation

Handled by doctors

Duration: triangular (10, 15, 20)

5. Diagnostics (Optional)

50% of patients require diagnostics:

X‑ray (60% of diagnostic cases)

Exponential (mean 20 minutes)

Lab (40%)

Exponential (mean 30 minutes)

6. Bed + Nurse Care

Requires both a bed and a nurse

Duration: triangular (5, 10, 15)

7. Discharge

Exponential distribution

Shorter for most patients, longer for some


TECH STACK

Python

SimPy - event simulation

NumPy — random distributions

SciPy — triangular distribution

Pandas — data aggregation

Matplotlib — visualization
