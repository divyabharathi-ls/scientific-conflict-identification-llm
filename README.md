# Scientific Conflict Identification Using LLMs

## Project Overview

This project investigates how effectively Large Language Models (LLMs) can identify and explain scientific disagreements between pairs of research papers.

The project compares two prompting strategies using the Gemini model:

1. **Zero-Shot Prompting:** The model identifies conflicts between two research papers using only the task instructions, without any examples.
2. **Few-Shot Prompting:** The model receives examples of previously analysed paper pairs along with their gold labels before identifying conflicts in a new pair.

The experiment uses three manually selected pairs of research papers and manually prepared gold labels to evaluate the model's predictions.

## Objectives

- Identify conflicting claims between two scientific papers.
- Classify disagreements using the six predefined conflict categories.
- Generate explanations describing the differences between the papers.
- Compare zero-shot and few-shot prompting strategies.
- Evaluate model predictions against manually prepared gold labels.

## Conflict Categories

The project uses the following six conflict categories:

1. **Contradictory Results:** Studies report opposing findings for the same research question.
2. **Methodological Disagreement:** Differences in methods, datasets, or experimental setups lead to different conclusions.
3. **Replication Failure:** A later study cannot reproduce an earlier study's results.
4. **Definition / Scope Mismatch:** Apparent conflicts arise from differences in definitions, populations, or conditions.
5. **Effect-Size Disagreement:** Studies find effects in the same direction but report substantially different magnitudes.
6. **Outdated Information:** An earlier claim is challenged by more recent evidence.

## Project Structure

```text
scientific-conflict-identification-llm/
│
├── data/
│   ├── gold_labels/
│   │   ├── pair_1.json
│   │   ├── pair_2.json
│   │   └── pair_3.json
│   │
│   ├── papers/
│   │   ├── pair_1/
│   │   │   ├── paper A.pdf
│   │   │   └── paper B.pdf
│   │   ├── pair_2/
│   │   │   ├── Paper A.pdf
│   │   │   └── Paper B.pdf
│   │   └── pair_3/
│   │       ├── Paper A.pdf
│   │       └── Paper B.pdf
│   │
│   └── paper_pairs.json
│
├── notebooks/
│   ├── few_shot.ipynb
│   └── zero_shot.ipynb
│
├── prompts/
│   ├── few_shot.txt
│   └── zero_shot.txt
│
├── reports/
│
├── results/
│   ├── few_shot/
│   │   ├── pair_1_few_shot.json
│   │   ├── pair_2_few_shot.json
│   │   └── pair_3_few_shot.json
│   │
│   └── zero_shot/
│       ├── pair_1_zero_shot.json
│       ├── pair_2_zero_shot.json
│       └── pair_3_zero_shot.json
│
├── .env
├── .gitignore
├── requirements.txt
├── test_gemini.py
└── README.md
```

## Technologies Used

- **Programming Language:** Python
- **LLM Provider:** Google Gemini API
- **Experiment Environment:** Jupyter Notebook
- **Data Format:** JSON
- **Version Control:** Git and GitHub

## Requirements

- Python 3.10 or later
- Google Gemini API key
- Jupyter Notebook
- Required Python packages listed in `requirements.txt`

## Setup and Installation

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd scientific-conflict-identification-llm
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with the URL of this GitHub repository.

### 2. Create a Virtual Environment

For macOS and Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

For Windows:

```bash
py -m venv .venv
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API Key

Create a `.env` file in the root directory of the project.

Add your Gemini API key:

```text
GEMINI_API_KEY=your_gemini_api_key
```

The API key is loaded using the `python-dotenv` package.

**Important:** Do not upload or commit your `.env` file to GitHub. Ensure it is included in `.gitignore`.

## Running the Experiments

Start Jupyter Notebook from the project root:

```bash
jupyter notebook
```

Open the `notebooks` directory and run the notebooks individually.

### 1. Zero-Shot Experiment

Open:

```text
notebooks/zero_shot.ipynb
```

Execution steps:

1. Load the required Python libraries.
2. Configure the Gemini API client.
3. Load the three paper pairs from `data/paper_pairs.json`.
4. Load the zero-shot prompt from `prompts/zero_shot.txt`.
5. Construct prompts using the two papers in each pair.
6. Send the prompts to the Gemini model.
7. Generate and save the predictions as JSON files.

Expected outputs:

```text
results/zero_shot/
├── pair_1_zero_shot.json
├── pair_2_zero_shot.json
└── pair_3_zero_shot.json
```

### 2. Few-Shot Experiment

Open:

```text
notebooks/few_shot.ipynb
```

Execution steps:

1. Load the required Python libraries.
2. Configure the Gemini API client.
3. Load the three paper pairs and their gold labels.
4. Load the few-shot prompt from `prompts/few_shot.txt`.
5. Prepare examples using the other paper pairs and their reference explanations.
6. Construct prompts for each target paper pair.
7. Send the prompts to the Gemini model.
8. Generate and save the predictions as JSON files.

The gold label belonging to the target pair is excluded from its few-shot examples to prevent information leakage.

Expected outputs:

```text
results/few_shot/
├── pair_1_few_shot.json
├── pair_2_few_shot.json
└── pair_3_few_shot.json
```

## Prediction Output Format

Each experiment generates a JSON file containing the following fields:

```json
{
    "conflicting_claim": "The conflicting claim identified between the papers.",
    "conflict_type": "The predicted conflict category.",
    "explanation": "An explanation describing the disagreement."
}
```

The generated predictions are stored separately from the manually prepared gold labels.

## Evaluation Criteria

The model predictions are evaluated against the gold labels using three criteria:

1. **Conflict Type:** Whether the model correctly identifies the conflict category.
2. **Conflicting Claim:** Whether the model identifies the actual point of disagreement between the papers.
3. **Explanation Quality:** A manual rating from 1 to 5, where 1 represents an incorrect explanation and 5 represents an explanation comparable to the reference explanation.

The evaluation is performed separately for the zero-shot and few-shot experiments.

## Reproducibility

To reproduce the experiments:

1. Clone the repository.
2. Install the required Python dependencies.
3. Configure the Gemini API key in the `.env` file.
4. Open the corresponding Jupyter notebook.
5. Execute all notebook cells in order.
6. Retrieve the generated JSON predictions from the respective results directory.

For consistent comparisons, use the same Gemini model identifier, generation settings, prompt templates, and input paper data used in the original experiments.

Note that API responses may vary due to model updates or provider-side changes. Therefore, repeated executions may not produce identical JSON outputs.

## Conclusion

This project provides a comparative analysis of zero-shot and few-shot prompting strategies for scientific conflict identification. By evaluating model-generated predictions against manually prepared gold labels, it examines the model's ability to identify conflicting claims, classify disagreements, and generate meaningful explanations.


### Handling Gemini API 503 Errors

If the Gemini API returns a **503 (Service Unavailable)** error, it usually means the service is temporarily overloaded or experiencing high demand.

- Rerun the failed notebook cell or API request.
- If the error persists, wait a little longer and retry.

**Note:** During periods of high server load, generating results may take longer than usual. 
