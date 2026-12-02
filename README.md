# IoT Healthcare Traffic Detection

This project reproduces the Random Forest experiment from *A Framework for
Malicious Traffic Detection in IoT Healthcare Environment* and tests whether
the same approach generalizes to an independent MQTT traffic dataset.

The implementation has two stages:

1. Train and evaluate a 10-feature Random Forest on the original ICU dataset.
2. Train a second model on the six features shared by ICU and MQTTset, then
   evaluate it on both a held-out ICU split and MQTTset without retraining.

## Main results

| Experiment | Evaluation data | Features | Accuracy | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|
| 1: paper reproduction | ICU test split | 10 | 99.6485% | 99.6460% | 99.5258% | 99.5858% |
| 2A: internal baseline | ICU test split | 6 | 99.3040% | 99.3241% | 99.0349% | 99.1793% |
| 2B: cross-dataset test | MQTTset | 6 | 66.8923% | 62.4426% | 99.5188% | 76.7370% |

The cross-dataset model retained high attack recall, but it incorrectly marked
14,555 of 20,000 legitimate MQTTset packets as malicious. This 72.78% false
positive rate shows that strong same-dataset performance did not transfer to a
new capture environment.

## Repository layout

```text
IoT-Healthcare-Traffic-Detection/
├── README.md
├── AI_AUDIT.md
├── requirements.txt
├── traffic_detection.ipynb
├── .gitignore
├── data/
│   ├── README.md
│   ├── icu/
│   └── mqttset/
└── results/
    ├── experiment_results.csv
    ├── performance_comparison.png
    └── confusion_matrix.png
```

Raw datasets are intentionally excluded from version control. The included
results are the outputs recorded in the source research notebook.

## Setup

Python 3.10 or newer is recommended.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab traffic_detection.ipynb
```

See [`data/README.md`](data/README.md) for the expected dataset files. Once the
data is in place, run the notebook from top to bottom. It discovers files
recursively, so the ICU CSV files may either sit directly under `data/icu/` or
inside the archive's `ICUDatasetProcessed/` folder.

## Method summary

- Labels: normal traffic = `0`; malicious traffic = `1`.
- Split: stratified 70/30 ICU train/test split with `random_state=42`.
- Classifier: 100-tree `RandomForestClassifier` with `random_state=42`.
- Missing values: constant imputation with `0`.
- Hexadecimal Wireshark fields: converted to integers before modeling.
- MQTTset sampling: first 20,000 rows per selected file; smaller files are used
  in full.
- Cross-dataset test: the six-feature model is trained only on ICU data and is
  applied to MQTTset without fitting or tuning on MQTTset.

The ten paper-selected features are `frame.time_delta`, `tcp.time_delta`,
`tcp.flags.ack`, `tcp.flags.push`, `tcp.flags.reset`, `mqtt.hdrflags`,
`mqtt.msgtype`, `mqtt.qos`, `mqtt.retain`, and `mqtt.ver`. The shared-feature
experiment omits `frame.time_delta` and the three TCP flag fields, leaving six
features that are consistently available in both dataset variants.

## Feature Selection

The original research paper used ten network traffic features to train the Random Forest model. After comparing the ICU Healthcare dataset with the independent MQTTset dataset, we identified six features that were consistently available across both datasets from the 10 paper-selected features.

### Shared Features

| Feature | Description |
|---|---|
| `tcp.time_delta` | Time between TCP packets within a stream |
| `mqtt.hdrflags` | MQTT header flags |
| `mqtt.msgtype` | MQTT message type |
| `mqtt.qos` | Quality of Service level |
| `mqtt.retain` | Message retention flag |
| `mqtt.ver` | MQTT protocol version |

### Excluded Features

The following four features were excluded from cross-dataset testing because they were not consistently available across both datasets:

- `frame.time_delta`
- `tcp.flags.ack`
- `tcp.flags.push`
- `tcp.flags.reset`

### Impact on Experimental Results

Experiment 1 used all ten original features, while Experiments 2A and 2B used only the six shared features.

Reducing the number of features had minimal impact on the model's performance within the original ICU dataset. However, testing the model on MQTTset resulted in a significant decrease in accuracy.

| Experiment | Features | Accuracy |
|---|---:|---:|
| Experiment 1 | 10 | 99.65% |
| Experiment 2A | 6 | 99.30% |
| Experiment 2B | 6 | 66.89% |

These results suggest that differences between the datasets, rather than feature reduction alone, may have contributed to the decrease in performance. Further testing would be necessary to determine the specific causes.

## Interpretation and limitations

MQTT fields are missing from 60–94% of the sampled MQTTset rows but are not
missing in the ICU export. Imputing these fields with zero creates a material
representation shift. The evaluation is packet-level, uses the first rows of
each MQTTset capture rather than a random sample, and covers only the
legitimate, brute-force, flood, and SlowITe files. These results therefore
measure this specific transfer experiment, not production readiness.

## Scholarly references and research lineage

### 1. Foundational research (2020)

Ghazanfar, S., Hussain, F., Rehman, A. U., Fayyaz, U. U., Shahzad, F., &
Shah, G. A. (2020). *IoT-Flock: An Open-source Framework for IoT Traffic
Generation*. IEEE International Conference on Emerging Trends in Smart
Technologies (ICETST).

- DOI: <https://doi.org/10.1109/ICETST49965.2020.9080732>
- Open-access version: <https://arxiv.org/abs/2004.00844>

This paper introduces IoT-Flock, an open-source framework for generating IoT
network traffic using the MQTT and CoAP protocols. It provides the
technological foundation for the original research by enabling the generation
of normal and malicious network traffic.

**Citation relationship:** The original research paper cites this work as
Reference [16] and uses IoT-Flock to generate the IoT healthcare dataset.

### 2. Original research (2021)

Hussain, F., et al. (2021). *A Framework for Malicious Traffic Detection in
IoT Healthcare Environment*. Sensors, 21(9), 3025.

- DOI: <https://doi.org/10.3390/s21093025>

This paper proposes a machine learning-based framework for detecting malicious
network traffic in IoT healthcare environments.

Our project partially reproduces its Random Forest classification methodology
and extends the investigation by evaluating the trained model on an independent
dataset, MQTTset, to examine cross-dataset generalization.

### 3. Subsequent research (2022)

Husnain, M., et al. (2022). *Preventing MQTT Vulnerabilities Using IoT-Enabled
Intrusion Detection System*. Sensors, 22(2), 567.

- DOI: <https://doi.org/10.3390/s22020567>

This research investigates MQTT protocol vulnerabilities and proposes an
intrusion detection mechanism that identifies and blocks malformed MQTT
packets at the network level.

**Citation relationship:** This paper explicitly cites the original 2021
research as Reference [1]. It continues the broader investigation of IoT
network security by focusing on protocol-level vulnerability detection and
prevention rather than directly extending the original Random Forest
classifier.

### Relationship to this project

The research lineage demonstrates the progression from IoT traffic generation
to machine learning-based malicious traffic detection and protocol-level
intrusion prevention.

This project contributes to this research area by investigating whether a
machine learning model trained on one IoT environment can reliably detect
malicious traffic in a different IoT environment.

## Data sources

- ICU source repository: <https://github.com/ThingzDefense/Malicious-Traffic-Detection-in-IoT-Healthcare-Environment>
- MQTTset dataset: <https://www.kaggle.com/datasets/cnrieiit/mqttset>

Review each dataset's license and terms before redistributing it. MQTTset is
identified in the source notebook as CC BY-NC-SA 4.0.

## Reviewer Analysis and Validation

As part of the project review, additional analysis was conducted to evaluate the reliability of the model and identify potential limitations.

The reviewer contributions included:

- Comparison of experimental results with the original research paper.
- Visualization of accuracy and classification errors.
- Calculation of additional performance metrics, including specificity and false-positive rates.
- Analysis of classification errors across individual traffic categories.
- Investigation of missing feature values.
- Identification of experimental limitations and recommendations for future research.

The review found that approximately 99.20% of classification errors in Experiment 2B came from normal traffic. These findings highlight the importance of evaluating model performance across independent datasets rather than relying solely on accuracy.

