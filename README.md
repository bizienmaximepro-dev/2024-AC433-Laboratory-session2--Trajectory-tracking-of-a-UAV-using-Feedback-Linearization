# Trajectory tracking using feedback linearization

This project follows the course on trajectory tracking. It provides hands-on experience with the concepts covered during the course **differential flatness applied to trajectory planning for robotic systems** through practical implementation.

It's also the sequel of **2024-AC433-Laboratory session1--Trajectory generation and implementation using differential flatness**

## Context 
This work was completed as part of **AC433 - Motion Planning and Control for Robotic Systems**.
"TP" stands for "Travaux Pratiques" (Lab Work).

## Architecture 
- `UAVFeedbackLinearize.slx` — Simulink file including the controller.
- `AC433_TP2.pdf` — Detailed report of the methodology and results.
- `Accref.mat`, `Positionref.mat`, `Psiref.mat`, `Veloref.mat` - Trajectory references to track (can be generated from TP1).

## Requirements

- Matlab, Simulink

## Usage
```matlab
run('UAVFeedbackLinearize.slx')
```

## Author
Maxime Bizien
