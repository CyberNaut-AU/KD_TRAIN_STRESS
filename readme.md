# Knowledge Discovery on Stress Dynamics During Train Commutes

Principal Investigator: Dr. Nectarios Costadopoulos, Charles Sturt University (CSU)

Supervisors: Assoc. Prof. Md Zahidul Islam & Dr. David Tien

Ethics Approval Reference 2019: H19112 (Human Research Ethics Committee, CSU)

Data Collection Period: 2019–2020

## 1. Research Context and Objectives

This dataset is derived from a PhD research investigation into methodologies for detecting chronic stress using physiological data collected via wearable sensors in unconstrained environments. The experiment took place from 18 November 2019 until 17 February 2020. The study focused on the urban commuting experience, specifically within the Sydney, Australia, rail network, where environmental stressors such as overcrowding, delays, and high passenger density are prevalent. The objective was to evaluate the reliability of wearable devices in capturing physiological indicators of stress during a typical daily commute, moving beyond controlled laboratory settings to real-world, "in-the-wild" applications. By integrating physiological modalities with environmental factors and subjective user reports, the study aims to develop more accurate models for real-time stress monitoring. Overall, 27 participants (41% Female and 59% Male) were enrolled, all the participants completed three days, some consecutively, some spread apart due to their work schedules. The fact the experiment had only five devices at its disposal, it proved a logistical exercise, because we had to time the completion of an experiment, the collection of the device and the device preparation for the next participant. Sometimes, participants forgot to charge the device, which turned off the device during the experiment. This was the case for two participants; there was battery failure halfway on the 3rd day, which meant 2.5 days of data was collected. All these issues will be noted next to the participant data collected.

## 2. Methodology and Data Collection

The data was collected using the Empatica E4 wearable device (a wrist-worn research-grade biosensor). The collection protocol focused on capturing physiological fluctuations linked to stressors during the period between leaving home for work and returning from work.

**Physiological Modalities Captured:**

* Electrodermal Activity (EDA) 
* Heart Rate (HR)
* Wrist Skin Temperature (TEMP)
* Three-axis Accelerometry (ACC)

**Supplementary Data:**

In addition to continuous physiological streams, the dataset includes subjective data collected via daily digital surveys (Google Forms). These surveys provided context regarding the user's perceived stress levels and environmental conditions.

## 3. Participant Inclusion and Exclusion Criteria

To ensure data consistency and minimize confounding variables, the following criteria were applied during the study:

* **Inclusion Criteria:**
  * Adults (18+ years).
  * Regular commuters using the train network for work or study at least three days per week.
* **Exclusion/Control Criteria:**
  * Participants on medication that could alter physiological or psychological states were excluded.
  * Data collection was restricted to business hours (commute start to commute end).
  * To prevent signal noise and artifacts, data recorded during sleep or high-intensity physical exercise (e.g. gym sessions, running) was excluded from the primary analysis.

## 4. Data Privacy and Anonymisation Protocols

This dataset has been fully de-identified in accordance with the ethical approval (H19112) to protect participant confidentiality.

* **Anonymisation Process:** All personally identifiable information (PII) has been removed. Participants were assigned a unique, non-sequential Participant ID.
* **Separation of Identifiers:** The link between contact information and Participant IDs was stored on a secure, password-protected system accessible only to the primary investigators and was not included in this released dataset.
* **Hardware Anonymisation:** Physiological data streams are linked only to a specific Device ID (e.g. "A01B0e"), which bears no relation to the participant's identity.

### De-identification and privacy safeguards

The released survey file and accompanying documentation were de-identified to reduce participant re-identification risk while retaining information required for temporal alignment and future stress and physiological research. Participant-level gender, home station names, and work station names were removed from the released survey file.

These variables were also removed from detailed participant-level manuscript reporting. Gender is retained in the manuscript only as aggregate cohort counts (11 female and 16 male). Age brackets, occupation, employment status, baseline perceived-stress information, commute duration, and exact train boarding and alighting times were retained. Age is therefore available in bracketed form rather than as exact ages.

The retained boarding and alighting times support alignment of survey responses with physiological recordings and have future value for stress and other physiological research. The replacement manuscript table presents demographic and commute characteristics at cohort level and does not reproduce individual home or work stations or individual train schedules.

These de-identification steps have been taken to reduce the risk of re-identification of individual participants.

## 5. Data Usage and Citation

Researchers using this dataset should cite the original study and acknowledge the Charles Sturt University Ethics Committee approval.

The dataset is intended for non-commercial research purposes in alignment with ethical approval H19112.

Citation Requested:

When using this dataset, please cite:

Costadopoulos, N. Islam, M. Z. & Tien, D. (2020). Knowledge Discovery on Stress Dynamics During Train Commutes [Data set]. Charles Sturt University. [https://github.com/CyberNaut-AU/KD_TRAIN_STRESS](https://github.com/CyberNaut-AU/KD_TRAIN_STRESS).

## 6. Directory Structure

This dataset contains high-resolution physiological signals and longitudinal survey data collected from commuters during train journeys. The dataset is organized into three main components: raw sensor logs, participant metadata/surveys, and pre-processed feature matrices suitable for machine learning classification.

```text
├── Research_Train_Commuting_Stress_Participant_Surveys_2019-2020.xlsx
├── E4_Participant_Readings/
│   └── PID_Day_N/
│       ├── ACC.CSV
│       ├── BVP.CSV
│       ├── EDA.CSV
│       ├── HR.CSV
│       └── TEMP.CSV
├── Processed_Participant_Data/
│   ├── ParticipantEXP_NUM_ALL_PID_ALL_ALL_FIELDS_MATRIX_MINS_SIGNALS.xlsx
│   └── ParticipantEXP_NUM_ALL_PID_ALL_ALL_FIELDS_MATRIX_SECS_SIGNALS.xlsx
└── Classification_Output/
    └── SysFor_PROCESSED_SIGNALS_KD_TRAIN_RULES_RulesKD_matrix.xlsx
```

## 7. File Descriptions

### 7.1 Survey & Metadata

File: `Research_Train_Commuting_Stress_Participant_Surveys_2019-2020.xlsx`

This file contains the ground-truth labels and qualitative context for the physiological signals. It includes:

* Participant Experiment Notes: Researcher observations regarding environmental conditions or anomalies.
* Initial Participant Surveys: Demographic information and baseline physiological/psychological profiles.
* Daily Longitudinal Surveys: Morning and afternoon survey responses captured via Google Forms, used to map subjective stress levels to specific time windows in the physiological data.

### 7.2 Raw Sensor Data (Unprocessed)

Folder: `E4_Participant_Readings/`

This folder contains the raw output from the Empatica E4 wearable device. Data is partitioned by Participant ID (PID) and Day of Collection. Each sensor is stored in its native frequency as follows:

| Sensor | Measurement Unit | Frequency (Hz) | Filename |
|:--- |:--- |:--- |:--- |
| Accelerometer (ACC) (3-axis) | gravitational force (g) | 32 Hz | ACC.CSV |
| Blood Volume Pulse (BVP) | Nanowatts ($nW$) | 64 Hz | BVP.CSV |
| Electrodermal Activity (EDA) | Microsiemens ($\mu S$) | 4 Hz | EDA.CSV |
| Heart Rate (HR) | Beats per Minute (bpm) | 1 Hz | HR.CSV |
| Wrist Skin Temperature (TEMP) | Celsius (°C) | 4 Hz | TEMP.CSV |

### 7.3 Processed Feature Matrices

Folder: `Processed_Participant_Data/`

These files are prepared for downstream statistical analysis and supervised machine learning. The raw signals have been cleaned, synchronized, and downsampled to reduce computational complexity.

`*.MATRIX_MINS_SIGNALS.xlsx`: Features aggregated at a 1-minute resolution. Each row represents a one-minute window, ideal for analyzing long-term trends and circadian rhythms.

`*.MATRIX_SECS_SIGNALS.xlsx`: Features aggregated at a 1-second resolution. This provides higher temporal granularity for detecting acute stress responses.

Key features in processed files:

* Signal Mapping: All physiological metrics are synchronized with the time-stamped survey results.
* Feature Engineering: Includes aggregated metrics across the specified timescales.

The final columns of each processed matrix contain the original survey score, its descriptive category, and the two derived classification targets.

| Survey value | Survey category | Label 1 | Label 2 |
|:--- |:--- |:--- |:--- |
| 1 | Relaxed | NoStress | NoStress |
| 2 | Calm | NoStress | NoStress |
| 3 | Neutral | NoStress | Stress |
| 4 | Annoyed | Stress | Stress |
| 5 | Angry | Stress | Stress |

Label 1 assigns scores 1-3 to NoStress and scores 4-5 to Stress. Label 2 assigns scores 1-2 to NoStress and scores 3-5 to Stress. Thus, Neutral is classified as Stress only under Label 2.

### 7.4 Classification Output

Folder: `Classification_Output/`

File: `SysFor_PROCESSED_SIGNALS_KD_TRAIN_RULES_RulesKD_matrix.xlsx`

This workbook contains 72,342 rule-level records generated by SysFor from the final per-second and per-minute matrices in Processed_Participant_Data/.

Each row represents an extracted decision rule together with its evaluation metrics, model configuration and experimental metadata. The final AIM4KD-calculated Score is included to support rule filtering. This score is distinct from the participant survey scores contained in the processed feature matrices.

**Key features in the rules file:**

* **Rule definition:** Rule contains the complete rule condition and predicted outcome, while Rule Length records the number of conditions. Target Class and Target Class Number identify the predicted class.
* **Rule evaluation:** Rule Support %, Rule Accuracy %, Rule Lift and Rule Recall % describe rule-level performance. Leaf Records and Leaf Misclassified provide the corresponding leaf-level record and misclassification counts.
* **Model context:** Instances, Number of Rules, Model Training Accuracy, Model Stratified Accuracy and Model Scheme describe the classification model and its configuration.
* **Experiment identification:** Participant_Num and Weka_Experiment_Name link each rule to its participant and source experiment.
* **Filtering and comparison:** TimeFrame distinguishes SECONDS from MINUTES experiments, LabelType distinguishes LABEL_1 from LABEL_2, and Score provides the AIM4KD-calculated value for filtering rules.

## 8. Technical Notes for Researchers

* **Signal Synchronization:** When performing custom analysis, please note that different sensors in the E4_Participant_Readings folder operate at different sampling rates (ranging from 1Hz to 64Hz). Resampling or interpolation may be required for multi-modal fusion.
* **Usage:** This dataset is intended for research purposes regarding stress detection and wearable sensor reliability.

## 9. LICENCE

> **DATASET EMBARGOED – AVAILABLE ONLY FOR PEER REVIEW**
>
> Access to this dataset is currently restricted. Dataset available only for peer review purposes.

This dataset - "Knowledge Discovery on Stress Dynamics During Train Commutes" (Costadopoulos, N. Islam, M. Z. & Tien, D. (2020)).
Knowledge Discovery on Stress Dynamics During Train Commutes [Data set]. Charles Sturt University. [https://github.com/CyberNaut-AU/KD_TRAIN_STRESS](https://github.com/CyberNaut-AU/KD_TRAIN_STRESS).) is licensed under the Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0). To view a copy of this licence, visit, [https://creativecommons.org/licenses/by-nc/4.0/](https://creativecommons.org/licenses/by-nc/4.0/) or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.

You are free to:

* Share — copy and redistribute the material in any medium or format.
* Adapt — remix, transform, and build upon the material.

Under the following terms:

* Attribution — You must cite the original study (below), provide a link to this licence and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
* NonCommercial — You may not use the material for commercial purposes. For-profit development or commercial deployment requires separate written permission from the Principal Investigator.
* No additional restrictions — You may not apply legal terms or technological measures that legally restrict others from doing anything the licence permits.

Ethics note: This dataset was collected under Charles Sturt University Human Research Ethics Committee approval H19112.

### Contact for Inquiries

For questions regarding data features, preprocessing, or metadata clarification, please contact the Principal Investigator:

Dr. Nectarios Costadopoulos  
Email: [ncostadopoulos@csu.edu.au](mailto:ncostadopoulos@csu.edu.au)
