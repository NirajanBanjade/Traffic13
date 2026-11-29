# Dataset Setup

Raw data is not committed to this repository. Place the two datasets in the
directories below before running `traffic_detection.ipynb`.

## ICU dataset

Download or clone the authors' repository:

<https://github.com/ThingzDefense/Malicious-Traffic-Detection-in-IoT-Healthcare-Environment>

Extract `ICUDatasetProcessed.zip` beneath `data/icu/`. The notebook searches
recursively, so either of these arrangements works:

```text
data/icu/Attack.csv
data/icu/environmentMonitoring.csv
data/icu/patientMonitoring.csv
```

or:

```text
data/icu/ICUDatasetProcessed/Attack.csv
data/icu/ICUDatasetProcessed/environmentMonitoring.csv
data/icu/ICUDatasetProcessed/patientMonitoring.csv
```

Expected row counts from the source experiment are 80,126 attack packets,
31,758 environment-monitoring packets, and 76,810 patient-monitoring packets.

## MQTTset

Download MQTTset from Kaggle:

<https://www.kaggle.com/datasets/cnrieiit/mqttset>

With Kaggle credentials configured, one option from the repository root is:

```bash
kaggle datasets download -d cnrieiit/mqttset -p data/mqttset --unzip
```

The notebook recursively locates the required files, normally found here:

```text
data/mqttset/Data/CSV/legitimate_1w.csv
data/mqttset/Data/CSV/bruteforce.csv
data/mqttset/Data/CSV/flood.csv
data/mqttset/Data/CSV/slowite.csv
```

Only these four files are used in the cross-dataset evaluation. The notebook
loads at most the first 20,000 rows of each file.

## Data handling

Do not commit raw captures, extracted CSV files, Kaggle credentials, or other
sensitive material. Review the source licenses and your institution's data
handling rules before sharing any dataset-derived artifacts.

