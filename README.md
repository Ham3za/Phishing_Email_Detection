# An Extended Multi-Agent Large Language Model Framework for Explainable Detection of AI-Generated Phishing Emails

## Project overview

This research compares a baseline role-specialised multi-agent LLM framework with an extended framework that incorporates an AI-Text-Origin Agent. The study evaluates phishing classification performance on human-attributed and LLM-generated emails and examines the traceability of agent-generated evidence and its association with final decisions.

## Framework architecture

- **Baseline:** Linguistic Analysis Agent, Psychological Analysis Agent, Sender Identity Analysis Agent and Baseline Meta-Judge.
- **Extended:** The same three specialist agents, an additional AI-Text-Origin Agent and an Extended Meta-Judge.

Both frameworks use the same underlying LLM. Shared specialist reports are reused for paired evaluation. The AI-Text-Origin Agent provides supplementary stylistic evidence; AI-like writing is not itself evidence of malicious intent.

The implementation is prompt-based (zero-shot); no LLM fine-tuning is performed. The archived agent prompts and message-construction functions are documented in `All_Agent_Prompts_v1.0.txt`. Version v1.0 is a retrospective documentation identifier.

## Datasets and experimental scope

| Category | Source | Valid paired evaluation emails |
|---|---|---:|
| D1 – Human-attributed | TREC 2007 legitimate emails and Nazario 2023–2025 phishing emails | 522 |
| D2 – LLM-generated | PhishFuzzer generated legitimate and phishing emails | 525 |
| **Total** | | **1,047** |

The development dataset contains 200 emails, with 199 valid paired predictions. The original held-out evaluation dataset contains 2,000 emails. Of these, 1,050 were attempted and 1,047 produced valid paired predictions (99.71% of the attempted cohort; 52.35% of the original held-out set). Three attempted emails did not yield complete paired predictions, and 950 were not attempted. The results apply to the revised cohort rather than the entire held-out dataset. The reason for the early stopping and any approval of the revised scope should be documented separately from the recorded results.

Preprocessing preserves linguistic and stylistic information while standardising text and decoding relevant headers, converting HTML to text and extracting observable sender and URL information. Exact duplicate filtering, seed-family restrictions and TF-IDF near-duplicate screening (cosine similarity threshold 0.92) are used to reduce leakage risk.

## Model configuration

| Parameter | Setting |
|---|---|
| Provider | NVIDIA NIM |
| Model identifier | `nvidia/nemotron-3.5-lightning-30b-a3b` |
| Temperature | 0.1 |
| Top-p | 0.95 |
| Seed | 42 |
| Output mode | Strict JSON schema |
| Streaming / thinking | Disabled |
| Specialist / judge maximum output tokens | 1,200 / 1,600 |
| Development execution dates (UTC) | 26 November 2026 |
| Final evaluation execution dates (UTC) | 27–30 November 2026 |

The original temperature of 0.1 is retained for both frameworks. Its superiority over temperature 0 has not been established. Changing this setting would constitute a new experimental condition and require separate evaluation.

## Final evaluation results

Results on 1,047 valid paired emails (from the saved notebook outputs):

| Metric | Baseline | Extended |
|---|---:|---:|
| Accuracy | 96.37% | 96.18% |
| Precision | 97.77% | 97.96% |
| Recall | 94.71% | 94.12% |
| F1-score | 96.22% | 96.00% |
| Macro-F1 | 96.36% | 96.17% |
| False-positive rate | 2.05% | 1.86% |

McNemar's two-sided exact test produced p-values of 1.0000 (D1), 0.3750 (D2) and 0.6875 (combined), with a significance level of 0.05. No statistically significant difference was established. This does not demonstrate equivalence or superiority of either framework.

The AI-Text-Origin Agent's analysis of the same 1,047 paired emails produced 246 correct provenance assessments, 213 incorrect assessments and 588 uncertain assessments. Overall agreement was 23.50%; agreement among the 459 decisive assessments was 53.59%. These results indicate limited reliability for standalone text-origin identification. Dataset provenance is used as the reference label, not independently verified authorship.

## Experimental run logs and storage

The complete original experimental records (approximately 550 MB, as reported) are retained outside Git. The notebook reads the original development and evaluation checkpoints from the following locations relative to the local project directory:

- `Results/development_results.sqlite3`
- `Results/evaluation_results.sqlite3`

These databases contain archived configurations, stored validated component outputs and execution statistics, including request metadata. They do not constitute complete verbatim transcripts of every original API request and response.

**Full-log storage location:** [Replace with the actual private local folder or restricted storage location of the complete experimental records before publishing.]

The repository should contain only a small, reviewed sample of original run records in `Sample_Logs/` (approximately 20 email-level examples, each containing the relevant component records). The original records remain separate from any fresh demonstration runs.

The notebook also includes an optional supplementary API demonstration that selects 20 emails from the original paired cohort (five per origin/class combination) and captures request arguments, API-returned responses and validated component outputs. If executed, these files are stored outside the repository under `~/Phishing_Private_Run_Logs/<run_id>/` as `API_Requests_Responses.jsonl` and `Sample_Run_Logs.json`. Any published supplementary sample must be labelled as a fresh demonstration, not as original experimental evidence. These runs do not change the reported evaluation results.

The full experimental records are retained for supervisor inspection, subject to applicable data-protection and access requirements. Raw datasets, full logs, databases, API credentials and unreviewed email content must not be committed to Git. Review sample records for personal information, sensitive content and secrets before sharing.

## Running the notebook

1. Install the required Python packages in a Jupyter environment: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, `pydantic`, `openai`, `langgraph` and `joblib`.
2. Run the notebook from the local project directory. Restore the original dataset files under `Datasets/TREC_2007/`, `Datasets/Nazarion/` and `Datasets/PhishFuzzer/`. The folder spelling `Nazarion` follows the implementation.
3. Restore the archived experimental splits (`Experimental_Data/development_200.csv`, `Experimental_Data/evaluation_2000.csv`, and `Experimental_Data/tfidf_vectorizer.joblib`) and the original SQLite checkpoints from private storage to reproduce the saved analyses.
4. Execute the existing phases using the archived configurations and checkpoints. Keep `RUN_EVALUATION_INFERENCE = False` when reproducing the existing evaluation. Do not regenerate the splits or overwrite the databases.
5. Only execute the optional supplementary demonstration if fresh API calls are intended. Provide the NVIDIA API key securely through the environment variable `NVIDIA_API_KEY` or the notebook's secure input prompt. Never place credentials in the repository.

The notebook is organised into 13 main phases, from environment setup to experimental configuration and methodological documentation, followed by the optional supplementary demonstration.

## Limitations

- TREC and Nazario originate from different collections and periods. Residual differences in embedded headers, signatures, date formats, encodings and writing conventions may introduce source-related bias.
- Text-only analysis does not verify sender authentication, external URLs or attachment behaviour.
- The revised sample size and limited number of discordant predictions constrain statistical inference and generalisability.
- Prompt-based AI-text-origin assessments are uncertain and do not prove authorship.
- Structural evidence auditability verifies traceability and evidence associations; it does not establish semantic explanation quality or correctness.
- Hosted model behaviour may change over time, and a fixed seed and low temperature do not guarantee identical responses.