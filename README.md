# DotStimVisual (Random Dot Motion Task)

This repository contains a PsychoPy experiment that measures a participant’s ability to judge the predominant motion direction in a random dot motion display.

## Task Overview
Participants complete trials where a field of moving dots appears inside a circular aperture.

On each trial:
- A fixation "+" is shown for a randomly chosen duration (0.5–1.5 s).
- A dot motion stimulus is presented.
- The dot motion has a fixed **direction**:
  - Right (0°) or Left (180°)
- The stimulus has a specified **coherence** level (signal strength):
  - [0.05, 0.1, 0.2, 0.4, 0.8]
- Participants respond using:
  - **Left arrow** and **Right arrow**
- “Correct” is defined by whether the participant’s arrow matches the predominant motion direction.
- Response time (RT) is recorded per trial.

## Output Data
The script saves an Excel file:
- `participant_nr_random_dot_motion.xlsx`
containing trial-by-trial fields such as:
- direction
- coherence
- correctness
- response
- RT
- fixation duration

## Visualizations
After the experiment ends, the script produces performance plots, including:
- **Proportion correct vs coherence** (psychometric curve-style plot)
  - This shows how accuracy changes as dot coherence increases.

## Authors / Notes
Built using PsychoPy and common scientific Python libraries (pandas, matplotlib, psychopy).
