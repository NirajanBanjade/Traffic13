# AI Usage Audit


## AI AUDIT Logistics
CS 4379H Cryptography, Fall 2026

Team name / number: Traffic13 / 13

Paper: *A Framework for Malicious Traffic Detection in IoT Healthcare Environment*

Paper Link: https://www.mdpi.com/1424-8220/21/9/3025

AI assistant(s) used: Claude (Sonnet 5.5)

## Scope

AI assistance was used to reorganize the existing `traffic_pjt.ipynb` research
material into a repository-ready project. The original notebook was treated as
read-only and was not modified.

## AI-assisted work

The assistant:

- inspected the source notebook's markdown, code, stored outputs, and metadata;
- created a portable research notebook using project-relative paths;
- organized the requested directory structure and wrote project documentation;
- transferred the recorded experiment metrics into a machine-readable CSV;
- regenerated the performance comparison and MQTTset confusion-matrix figures
  from the exact numeric results stored in the source notebook;
- added dependency and ignore files; and
- checked the generated files, notebook JSON, images, and source-notebook hash.

## Human-provided material

The research question, methodology, code logic, feature choices, dataset
selection, experiment design, interpretations, and recorded metrics came from
`traffic_pjt.ipynb`. The requested repository structure was also supplied by
the project owner.

## Generated or transformed artifacts

| Artifact | How AI was involved | Source of factual content |
|---|---|---|
| `README.md` | Reorganized and edited project documentation | Source notebook |
| `traffic_detection.ipynb` | Refactored the implementation to use local relative paths and save outputs | Source notebook code and outputs |
| `experiment_results.csv` | Structured recorded metrics as CSV | Source notebook outputs |
| `performance_comparison.png` | Regenerated grouped bars | Experiment 2A/2B recorded metrics |
| `confusion_matrix.png` | Generated heat map | Recorded matrix `[[5445, 14555], [117, 24199]]` |
| `data/README.md` | Documented placement and provenance | Source notebook |
| `requirements.txt`, `.gitignore` | Added reproducibility and repository hygiene | Imports and paths in the source notebook |

## Validation performed

- Confirmed the source notebook contained 55 cells and remained byte-for-byte
  unchanged after project creation.
- Confirmed the new notebook is valid notebook-format JSON.
- Confirmed all requested paths exist.
- Confirmed the CSV metrics agree with the stored notebook outputs.
- Confirmed both PNG result files are valid, non-empty images.

The full experiments were not re-run because the raw ICU and MQTTset datasets
are not present in this repository. The included metrics and plots are faithful
to the stored outputs rather than a new execution.

## Risks and limitations

- AI-generated documentation can contain wording errors even when numeric
  values are copied exactly; researchers should review it before publication.
- The refactored notebook should be executed after datasets are installed to
  confirm behavior in the target environment.
- Dataset licensing, institutional requirements, and citation formatting need
  final human review.
- The high cross-dataset false-positive rate is a research result, not evidence
  that this model is safe for clinical or operational deployment.
## Reviewer AI Usage

AI assistance was used during the review process to help develop additional visualizations, calculate performance metrics, interpret experimental results, and organize the written reviewer assessment.

The analysis was based on the existing experimental results and dataset information. AI also assisted with identifying potential limitations and suggesting directions for future research. The reviewer examined the generated outputs and incorporated the findings into the final notebook.

## Quanta AI Usage

AI was used in assistnace for the "Impact" section in the presentation for how the paper made an impact (why it's contributions were needed). Also, for coming up with possible future works where other research can be done based on this paper. This was reviewed and supported by the "Conclusion" section from the paper.

## Disclosure statement

Suggested disclosure: "AI assistance was used to restructure documentation,
refactor notebook paths, and generate repository artifacts. The experiment
design, code logic, recorded results, and scientific interpretation originated
from the author's source notebook and were reviewed against its stored output."

