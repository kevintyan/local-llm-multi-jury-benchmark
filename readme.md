# Local Small-LLM Multi-Jury Benchmark (Ollama)

A reproducible, fully local evaluation framework for benchmarking compact open-weight language models (**1.7B–3.8B parameters**) using [Ollama](https://ollama.com)'s OpenAI-compatible API—without relying on paid cloud APIs.

## Research Objective

Small local LLMs are increasingly used for privacy-first and offline workflows, yet evaluating them with a single subjective prompt or a single LLM judge can produce noisy, biased rankings. This mini-research project combines:

1. **Deterministic Objective Accuracy (Part A):** Five verifiable tasks (Logic, Arithmetic, Python Code Tracing, Instruction Following, and Strict JSON) run at `temperature=0.0` and graded in pure Python.

2. **Blind Multi-Jury Reasoning Evaluation (Part B):** An open-ended reasoning prompt answered by all models, anonymized as `Competitor 1..N`, and independently scored (1–10), ranked, and critiqued by a 3-model local jury panel.

## Models Evaluated

| Role | Models | 
| ----- | ----- | 
| **Competitors (5)** | `phi3:3.8b`, `smollm2:1.7b`, `qwen2.5:3b`, `llama3.2:3b`, `gemma2:2b` | 
| **Question Generator** | `llama3.2:3b` | 
| **Jury Panel (3 Judges)** | `qwen2.5:3b`, `gemma2:2b`, `phi3:3.8b` | 

## Methodology & Bias Controls

* **Blind Evaluation:** Model names are stripped and replaced with `Competitor 1..N` before submissions are sent to the jury.

* **Self-Preference Bias Mitigation:** Because jury models also compete, the leaderboard tracks **Peer-Only Avg** (excluding any judge's vote on its own answer) alongside **All-Judge Avg** and **Self-Bias Δ** (`self_score - peer_avg`).

* **Disagreement & Completeness Tracking:** Calculates **Judge StdDev** across the panel and flags any judge that fails to evaluate all 5 competitors as `INCOMPLETE`, excluding partial judges from the final averages when complete judges are available.

* **Hardware Telemetry:** Measures wall-clock latency (`s`), generation throughput (`tokens/sec`), and conciseness constraint compliance (`<= 3 sentences`).

* **Composite Score (`/100`):** Weighted `50% Objective Accuracy + 50% Peer-Only Jury Score`.

## Repository Structure

```
local-llm-multi-jury-benchmark/
├── local_llm_multi_jury_benchmark.ipynb   # Main benchmark notebook
├── README.md                              # Project documentation
└── benchmark_outputs/                     # Auto-generated when the notebook runs
    ├── benchmark_results.csv              # Tabular summary metrics
    ├── benchmark_results.json             # Full structured results & critiques
    ├── chart1_objective_vs_jury.png       # Objective accuracy vs. jury score (±SD)
    ├── chart2_judge_heatmap.png           # Judge × Competitor score matrix
    └── chart3_efficiency_frontier.png     # Composite score vs. tokens/sec
```

## Optional Setup: Install Ollama & Pull Models

Skip this section if you already have Ollama running and all five models downloaded.

### 1. Install Ollama

* **macOS / Windows:** Download and run the installer from [ollama.com/download](https://ollama.com/download).

* **Linux:**

  ```bash
  curl -fsSL https://ollama.com/install.sh | sh
  ```

### 2. Start the Ollama Server

Verify Ollama is running by visiting `http://localhost:11434` in your browser (it should display `Ollama is running`), or start it manually in a terminal:

```bash
ollama serve
```

### 3. Pull the Required Models

Download the five models used in this benchmark (keep the Ollama server running in another terminal if needed):

```bash
ollama pull phi3:3.8b
ollama pull smollm2:1.7b
ollama pull qwen2.5:3b
ollama pull llama3.2:3b
ollama pull gemma2:2b
```

Verify they are installed:

```bash
ollama list
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/kevintyan/local-llm-multi-jury-benchmark.gitlocal-llm-multi-jury-benchmark.git
cd local-llm-multi-jury-benchmark
```

### 2. Set Up a Python Environment

Requires **Python 3.10+**.

**Using `venv` and `pip`:**

```bash
python -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install openai requests matplotlib ipykernel jupyter
```

**Or using `uv`:**

```bash
uv venv
uv pip install openai requests matplotlib ipykernel jupyter
```

### 3. Execute the Notebook

1. Open `local_llm_multi_jury_benchmark.ipynb` in **VS Code** (with the Jupyter extension) or launch Jupyter Lab:

   ```bash
   jupyter lab
   ```

2. Select the `.venv` Python kernel.

3. Run all cells from top to bottom (**Run All**).

### Hardware & Runtime Disclaimer

> **Note:** Execution time, latency, and `tokens/sec` will vary significantly depending on your hardware.
>
> All benchmark runs in this repository were executed on a **MacBook Pro (13-inch, Early 2015)** with an **Intel Core i7 Dual-Core 3.1 GHz** processor and **16 GB DDR3 (1867 MHz)** RAM (CPU-only inference, no dedicated GPU acceleration).
>
> On newer Apple Silicon Macs (M1/M2/M3/M4) or machines with a dedicated GPU, this notebook will run substantially faster. Conversely, on older CPU-only hardware, the multi-jury step—especially `phi3:3.8b`—can take several minutes. To speed up iteration on CPU, you can remove `phi3:3.8b` from `JUDGE_MODELS` in Section 1.

## Results & Visualizations

### Combined Benchmark Leaderboard

**Generated Question (`llama3.2:3b`):**
> If you were given the ability to witness and record a single pivotal moment from human history, what would it be and why?

**Active Jury Panel:** `qwen2.5:3b`, `gemma2:2b`, `phi3:3.8b`

| Rank | Model | Composite (/100) | Objective Acc | Peer Avg (/10) | Judge StdDev | Self-Bias Δ | Concise | Latency (s) | Speed (tok/s) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `llama3.2:3b` | **56.6** | 40.0% (2/5) | 7.33 | ±1.89 | N/A | OVER | 57.34 | 3.49 |
| 2 | `phi3:3.8b` | **55.0** | 20.0% (1/5) | 9.00 | ±0.47 | -1.00 | OVER | 99.88 | 2.00 |
| 3 | `smollm2:1.7b` | **51.6** | 40.0% (2/5) | 6.33 | ±1.70 | N/A | OVER | 40.17 | 4.98 |
| 4 | `qwen2.5:3b` | **50.0** | 20.0% (1/5) | 8.00 | ±0.94 | -1.00 | OVER | 42.47 | 4.71 |
| 5 | `gemma2:2b` | **40.0** | 40.0% (2/5) | 4.00 | ±1.70 | +1.00 | OVER | 63.82 | 3.13 |

### Objective Mini-Suite Breakdown

| Model | Logic | Arithmetic | Code Trace | Instruction | Strict JSON | Accuracy | Avg Latency (s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `phi3:3.8b` | PASS | FAIL | FAIL | FAIL | FAIL | **20.0%** (1/5) | 24.82 |
| `smollm2:1.7b` | PASS | FAIL | FAIL | FAIL | PASS | **40.0%** (2/5) | 4.45 |
| `qwen2.5:3b` | FAIL | FAIL | FAIL | FAIL | PASS | **20.0%** (1/5) | 6.64 |
| `llama3.2:3b` | FAIL | FAIL | FAIL | PASS | PASS | **40.0%** (2/5) | 6.08 |
| `gemma2:2b` | PASS | FAIL | PASS | FAIL | FAIL | **40.0%** (2/5) | 5.80 |

### Key Findings

- **Objective vs. Subjective Split:** `phi3:3.8b` earned the highest jury consensus (`9.00/10`, lowest variance at `±0.47`), but `llama3.2:3b` edged ahead in the composite score (`56.6` vs. `55.0`) due to higher objective accuracy (`40%` vs. `20%`).
- **Speed vs. Quality Tradeoff:** `smollm2:1.7b` (`4.98 tok/s`, `40.17s`) and `qwen2.5:3b` (`4.71 tok/s`, `42.47s`) were more than **2× faster** on CPU than `phi3:3.8b` (`2.00 tok/s`, `99.88s`), making `qwen2.5:3b` (`8.00/10` peer avg) a strong local throughput-to-quality option.
- **Small-Judge Variance & Self-Bias:** Judge disagreement was highest on `llama3.2:3b` (`±1.89`, receiving `6/10` from two judges and `10/10` from `phi3:3.8b`). Self-preference bias was mixed rather than uniformly positive: `gemma2:2b` rated itself higher than peers (`+1.00`), while both `phi3:3.8b` and `qwen2.5:3b` rated themselves lower (`-1.00`).
- **Prompt-Chaining Artifact (`Concise: OVER`):** The question generator (`llama3.2:3b`) dropped the `2–3 sentences max` constraint from the generated prompt, causing all 5 competitors to exceed 3 sentences and hit the `200`-token cutoff. Full model responses and per-judge critiques are preserved inside `local_llm_multi_jury_benchmark.ipynb`.

### Visualizations

![Objective Accuracy vs. Multi-Jury Score](benchmark_outputs/chart1_objective_vs_jury.png)

![Judge × Competitor Heatmap](benchmark_outputs/chart2_judge_heatmap.png)

![Local Efficiency Frontier](benchmark_outputs/chart3_efficiency_frontier.png)

## Limitations & Future Work

* **Objective Sample Size:** The 5-task objective mini-suite provides a fast directional baseline on local hardware; expanding to 20–50 tasks would improve statistical confidence.

* **Position Bias:** Competitors are presented in a fixed order (`Competitor 1..N`) to every judge. Randomizing presentation order per judge would further isolate positional bias.

* **Hardware Dependency:** Latency and `tokens/sec` depend heavily on local CPU/GPU architecture, RAM bandwidth, and model quantization.