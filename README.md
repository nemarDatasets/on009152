[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on009152-blue)](https://doi.org/10.82901/nemar.on009152)

# EEG, gaze, and hand kinematics during the preparation and execution of interceptive movements

## Summary

This dataset contains EEG, eye-tracking, cursor trajectory, and trial-level behavioral data from 34 healthy adults performing a manual interception task. Participants intercepted targets moving along a circular trajectory at three angular velocities: 75, 105, and 135 degrees per second. Targets could appear on either the left or right side of the screen. Target motion direction and speed were specified 2 seconds before target motion onset, allowing advance motor preparation. (One participant was excluded from the original study analysis due to non-adherence to task instructions. Participant exclusion information is documented in participants.tsv.)

Further details regarding the experimental paradigm and data acquisition are provided in the associated study, "Sensorimotor beta oscillations during the preparation and execution of manual interception".

## Behavioral data organization

Each participant completed one experimental session comprising nine behavioral blocks. Each block has a trial-summary TSV with 42 rows, one per trial, and a separate sample CSV containing cursor, eye-tracking, target, and timing measurements.

- **Trial summaries (`*_beh.tsv`):** contain trial number, target condition, outcome, feedback, and trigger/timing fields. Column definitions and trigger-code meanings are provided in the shared `task-cmt_beh.json` at the dataset root.
- **Sample logs (`*_samples.csv`):** contain 32 columns, including trial and sample indices, cursor, target, and eye coordinates, pupil areas, timestamps, and trigger markers. Column definitions are provided in sourcedata/cursor_and_eyetracking/task-cmt_samples.json.

Match each sample log to its trial-summary table using the participant and behavioral block (`run`) in the filename, then use `trial` to link rows. `sample_index` starts at 1 within each trial and is not an EEG sample index. Samples are logged during the start hold, target preview, target motion, and successful-contact display. Feedback, return-to-start, and intertrial waits are not sampled. The logs follow the task loop rather than a fixed sampling rate.

Behavioral `run` numbers identify blocks. Some participants' EEG recordings are split across multiple EDF files from the same session. EEG `run` identifiers distinguish recording segments only; they do not represent separate sessions or conditions and should not be matched directly to behavioral block numbers. For participants with multiple EDF files, concatenate the segments in acquisition order into one EEG recording per participant for analysis, retaining segment boundaries and accounting for any gaps between recordings.

Use corresponding EEG triggers to align the EEG, cursor, and eye-tracking data, accounting for recording-segment offsets. In the sample logs, `EEGTrigger` marks the first logged sample after the corresponding hardware trigger. Trigger codes and timing limitations are described in the shared JSON files.

## Repository structure

Main dataset files and data directories:

```text
CMT_BIDS/
  README
  CHANGES
  dataset_description.json
  participants.tsv
  participants.json
  task-cmt_eeg.json
  task-cmt_beh.json
  sub-XX/
    eeg/
      sub-XX_task-cmt_acq-recording_run-YY_eeg.edf
    beh/
      sub-XX_task-cmt_acq-block_run-ZZ_beh.tsv
  sourcedata/
    cursor_and_eyetracking/
      task-cmt_samples.json
      sub-XX/
        beh/
          sub-XX_task-cmt_acq-block_run-ZZ_samples.csv
```

`XX` identifies the participant, `YY` an EEG recording segment, and `ZZ` a behavioral block. Matching behavioral and sample files share the same participant and block identifiers. The JSON files describe columns, units, and codes; the TSV files contain the observations.

`participants.tsv` contains participant ID, age, sex, handedness, weight, and height; `participants.json` defines these fields and units. The dataset contains 40 EDF recordings across 34 participants, 306 behavioral trial-summary TSVs, and 306 sample CSVs. Shared EEG metadata, including the documented 1000 Hz sampling frequency, are in `task-cmt_eeg.json`.

## Contact
    * If you have any questions or comments, please contact:
    * Dr. Tarkeshwar Singh: tsingh@psu.edu