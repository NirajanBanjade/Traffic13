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

## Interpretation and limitations

MQTT fields are missing from 60–94% of the sampled MQTTset rows but are not
missing in the ICU export. Imputing these fields with zero creates a material
representation shift. The evaluation is packet-level, uses the first rows of
each MQTTset capture rather than a random sample, and covers only the
legitimate, brute-force, flood, and SlowITe files. These results therefore
measure this specific transfer experiment, not production readiness.

## Data sources

- ICU source repository: <https://github.com/ThingzDefense/Malicious-Traffic-Detection-in-IoT-Healthcare-Environment>
- MQTTset dataset: <https://www.kaggle.com/datasets/cnrieiit/mqttset>

Review each dataset's license and terms before redistributing it. MQTTset is
identified in the source notebook as CC BY-NC-SA 4.0.

